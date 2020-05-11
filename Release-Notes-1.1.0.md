## Release 1.1.0

### Overview
Release 1.1.0 sees the addition of several new features. The minor version number has been increased to indicate the availability of these new features. There should be no impact to previous compatibility.

### Upgrade Steps
Adjust build tool to import newest version. Installation instructions can be found on [Maven Central](https://search.maven.org/artifact/com.jubalrife/knucklebones)

### Breaking Changes
none

### New Features
#### Shorter Stacktraces
A configuration has been added to the Knucklebones exception which will, by default, shorten exception stacktraces so that they do not include the internal knucklebones paths.

Consider the following class
```java
public class A {

    public void method() {
        methodA();
    }

    public void methodA() {
        methodB();
    }

    public void methodB() {
        methodC();
    }

    public void methodC() {
        Persistence persistence = new PersistenceFactory(JdbcConnectionPool.create("jdbc:h2:mem:test", "sa", "sa")).create();
        persistence.createNativeQuery("SELECT * FROM NotARealTable").findResults();
    }

    public static void main(String[] args) {
        KnuckleBonesException.SHALLOW_STACKTRACE = false;//the default value is true
        new A().method();
    }
}
```
Executing while KnuckleBonesException.SHALLOW_STACKTACE = false will result in the following stacktrace
```
Exception in thread "main" com.jubalrife.knucklebones.v1.exception.KnuckleBonesException$CouldNotFetchData: Failed to fetch data
	at com.jubalrife.knucklebones.v1.UncheckedNativeQueryImp.findResults(UncheckedNativeQueryImp.java:83)
	at yourproject.A.methodC(A.java:24)
	at yourproject.A.methodB(A.java:19)
	at yourproject.A.methodA(A.java:15)
	at yourproject.A.method(A.java:11)
	at yourproject.A.main(A.java:29)
Caused by: org.h2.jdbc.JdbcSQLException: Table "NOTAREALTABLE" not found; SQL statement:
SELECT * FROM NotARealTable [42102-148]
Caused by: org.h2.jdbc.JdbcSQLException: Table "NOTAREALTABLE" not found; SQL statement:

	at org.h2.message.DbException.getJdbcSQLException(DbException.java:327)
	at org.h2.message.DbException.get(DbException.java:167)
	at org.h2.message.DbException.get(DbException.java:144)
	at org.h2.command.Parser.readTableOrView(Parser.java:4562)
	at org.h2.command.Parser.readTableFilter(Parser.java:1020)
	at org.h2.command.Parser.parseSelectSimpleFromPart(Parser.java:1622)
	at org.h2.command.Parser.parseSelectSimple(Parser.java:1729)
	at org.h2.command.Parser.parseSelectSub(Parser.java:1616)
	at org.h2.command.Parser.parseSelectUnion(Parser.java:1461)
	at org.h2.command.Parser.parseSelect(Parser.java:1449)
	at org.h2.command.Parser.parsePrepared(Parser.java:401)
	at org.h2.command.Parser.parse(Parser.java:275)
	at org.h2.command.Parser.parse(Parser.java:247)
	at org.h2.command.Parser.prepare(Parser.java:201)
	at org.h2.command.Parser.prepareCommand(Parser.java:214)
	at org.h2.engine.Session.prepareLocal(Session.java:425)
	at org.h2.engine.Session.prepareCommand(Session.java:374)
	at org.h2.jdbc.JdbcConnection.prepareCommand(JdbcConnection.java:1056)
	at org.h2.jdbc.JdbcPreparedStatement.<init>(JdbcPreparedStatement.java:71)
	at org.h2.jdbc.JdbcConnection.prepareStatement(JdbcConnection.java:233)
	at org.h2.jdbc.JdbcConnection.prepareStatement(JdbcConnection.java:990)
	at com.jubalrife.knucklebones.v1.PreparedStatementExecutor.execute(PreparedStatementExecutor.java:16)
	at com.jubalrife.knucklebones.v1.UncheckedNativeQueryImp.findResults(UncheckedNativeQueryImp.java:62)
	... 5 more

```

Executing while KnuckleBonesException.SHALLOW_STACKTRACE = true (the default value) will yield the following
```
Exception in thread "main" com.jubalrife.knucklebones.v1.exception.KnuckleBonesException$CouldNotFetchData: Failed to fetch data
	at yourproject.A.methodC(A.java:24)
	at yourproject.A.methodB(A.java:19)
	at yourproject.A.methodA(A.java:15)
	at yourproject.A.method(A.java:11)
	at yourproject.A.main(A.java:28)
Caused by: org.h2.jdbc.JdbcSQLException: Table "NOTAREALTABLE" not found; SQL statement:
Caused by: org.h2.jdbc.JdbcSQLException: Table "NOTAREALTABLE" not found; SQL statement:

SELECT * FROM NotARealTable [42102-148]
```
This feature was requested so that users of knucklebones would not have to dig through large stacktraces to find where errors were originating within user generated code. The feature is toggleable so that a full stacktrace can still be acquired if the shortened stacktrace is not enough for debugging purposes.

#### Register Types with PersistenceFactory
It was requested that types could be registered with a PersistenceFactory. This type support would then be inherited by all Persistence instances created from the factory. This can be done by calling getSupportedTypes on an instance of PersistenceFactory and then registering types in the same way as they are registered with the Persistence.

```java
factory.getSupportedTypes().registerType(/*parameters*/);
```
#### Allow PersistenceFactory to be initialized with a different connection factory
It was requested that PersistenceFactory be allowed to take a generic factory for producing Connections upon construction. Previously, only a DataSource could be provided. PersistenceFactory now has the option to pass a ConnectionFactory upon construction.

ConnectionFactory is an interface that looks as follows
```java
public interface ConnectionFactory{
    Connection create() throws Exception;
}
```
#### Added "In Transaction" utility
It was requested that a feature be added to allow an operation to be executed atomically while handling the automated transaction control

Persistence gained a static method inTransaction which can be used as follows
```java
PersistenceFactory factory; //initialize factory
Persistence.inTransaction(
        factory,
        new Persistence.TransactionWrappedOperation() {
            @Override
            public void run(Persistence persistence) throws Exception {
                //work happens here
            }
        },
        new Persistence.ErrorHandler() {
            @Override
            public void accept(Exception e) {
                //exception handling happens here
            }
        }
);
```

The Persistence object handed to the run method of the TransactionWrappedOperation is limited and will throw exceptions if any of the following methods are called
 - begin
 - rollback
 - commit
 - getConnection
These methods are not allowed since the transaction control has been moved into the inTransaction method.
If any exception is thrown during this operation, the exception will be handled by the ErrorHandler

### Bug Fixes
none

### Improvements
none
