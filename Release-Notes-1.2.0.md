## Release 1.2.0

### Overview
Release 1.2.0 sees the addition of new ways to handle Persistence transactions as well as an adjustment to the transaction handling so that the original error is not lost when the rollback fails. The minor version number has been increased to indicate the availability of these new features. There should be no impact to previous compatibility.

### Upgrade Steps
Adjust build tool to import newest version. Installation instructions can be found on [Maven Central](https://search.maven.org/artifact/com.jubalrife/knucklebones)

### Breaking Changes
none

### New Features
#### non-static inTransaction on Persistence
In version 1.1.0 a static method was introduced to Persistence which could handle a transaction in a method call. The method was inTransaction and it had the following signature
```java
static void inTransaction(PersistenceFactory factory, TransactionWrappedOperation inTransaction, ErrorHandler errorHandler) {
     //omitted for brevity
}
```
As an improvement to this feature, a non static method has been added to Persistence which will use the instance it is called from. This method appears as follows
```java
void inTransaction(TransactionWrappedOperation inTransaction, ErrorHandler errorHandler){
     //omitted for brevity
}
```
This will allow for transactions to be used on an existing persistence as follows
```java
PersistenceFactory factory;//assume this is configured or created elsewhere
try (Persistence persistence = factory.create()) {
     //other work happens outside of a transaction
     persistence.inTransaction(
          p->{
               //work happens with p in transaction
          },
          e->{}//errors are ignored in this example
     }
     //work can continue outside of the transaction with the same persistence
}
```
The Persistence object handed to the run method of the TransactionWrappedOperation is limited and will throw exceptions if any of the following methods are called
 - begin
 - rollback
 - commit
 - getConnection
 - inTransaction

These methods are not allowed since the transaction control has been moved into the inTransaction method.
If any exception is thrown during this operation, the exception will be handled by the ErrorHandler


#### inTransaction on PersistenceFactory instance
An inTransaction method, similar to what exists on Persistence, is now available from the PersistenceFactory.
The method signature is as follows
```java
void inTransaction(Persistence.TransactionWrappedOperation inTransaction, Persistence.ErrorHandler errorHandler){
     //omitted for brevity
}
```
When called, the factory instance will create a persistence, perform the provided work within a transaction on that created instance, and close the persistence when it is completed.
Usage appears as follows
```java
PersistenceFactory factory;//assume a factory is configured here
factory.inTransaction(
     p->{
          //work can be done here using the Persistence p
     },
     e->{}//errors are ignored in this example
);
```
The Persistence object handed to the run method of the TransactionWrappedOperation is limited and will throw exceptions if any of the following methods are called
 - begin
 - rollback
 - commit
 - getConnection
 - inTransaction

These methods are not allowed since the transaction control has been moved into the inTransaction method.
If any exception is thrown during this operation, the exception will be handled by the ErrorHandler

### Bug Fixes
- Persistence.inTransaction has been adjusted so that the initial exception is not lost when a rollback fails unexpectedly. The original exception will now be added as a suppressed exception to the exception generated when the rollback fails.

### Improvements
none
