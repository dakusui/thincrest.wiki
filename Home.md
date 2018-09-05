When you test a Java class ```BankAccount```, don't you think that it's cool if you can get a comparison window like this?

![screenshot from 2018-09-06 03-39-02](https://user-images.githubusercontent.com/529265/45114161-32748b00-b187-11e8-8cf1-134771092a87.png)

```thincrest``` library is for that.

Suppose that you have a class to be tested like this.

```java
  public static class BankAccount {
    public static class Record {
      public enum Type {
        WITHDRAW,
        DEPOSIT
      }

      private final Type type;
      private final int  amount;

      public Record(Type type, int amount) {
        this.type = type;
        this.amount = amount;
      }

      public Type getType() {
        return this.type;
      }

      public int getAmount() {
        return this.amount;
      }

      @Override
      public String toString() {
        return String.format("%s:%s", this.type, this.amount);
      }
    }

    final String name;
    int          balance;
    List<Record> history = new LinkedList<>();

    public BankAccount(String name) {
      this.name = name;
    }

    public String getName() {
      return this.name;
    }

    public int getBalance() {
      return balance;
    }

    public void deposit(int amount) {
      this.balance += amount;
      this.history.add(new Record(Record.Type.WITHDRAW /* BUG! */, amount));
    }

    public void withdraw(int amount) {
      this.balance -= amount;
      this.history.add(new Record(Record.Type.WITHDRAW, amount));
    }

    public List<Record> getHistory() {
      return Collections.unmodifiableList(this.history);
    }

    @Override
    public String toString() {
      return "BankAcccount:" + this.name;
    }
  }

```

And your test scenario looks like this.

```java
    BankAccount bankAccount = new BankAccount("John Doe");
    bankAccount.deposit(1000);
    bankAccount.withdraw(110);
```

The assertion you would write will be like this.

```java
    assertThat(
        bankAccount,
        allOf(
            asString("getName").equalTo("John Doe").$(),
            asInteger("getBalance").equalTo(890).$(),
            asObject(call("getHistory").andThen("get", 0).andThen("getType").$())
                .equalTo(BankAccount.Record.Type.DEPOSIT).$()
        )
    );
```

# Known issues
## A comparison window of IntelliJ gives broken information
This behavior was found as [Issue-19](https://github.com/dakusui/thincrest/issues/19) of ```thincrest```
If a comparison window of IntelliJ gives broken information like following,
![screen shot 2018-08-24 at 5 43 46 am](https://user-images.githubusercontent.com/529265/44551042-f130b400-a760-11e8-8d22-436236fc1079.png)

this behavior is caused by an IntelliJ side's bug described as [IDEA-193010](https://youtrack.jetbrains.com/issue/IDEA-193010).
Use Intellij not having this bug (previous to 2018.1 or newer than it) is the solution.
Or you can print the strings (```message```, ```expected```, and ```actual``` that you are passing to ```ExecutionFailure```'s constructor) would be a workaround.