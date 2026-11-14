# Conversation Record: SC2002 Turn-based Restaurant Assignment Evaluation

## User Prompt
Without editing any file, in the given project folder, evaluate any syntax errors and mistakes and how you would correct them

---

## Evaluation & Response

An evaluation of the codebase in **`SC2002-Turn-based-Restaurant-Assignment`** across all three stages (`stage1`, `stage2`, and `stage3`), covering syntax errors, operational mistakes, and design/code quality improvements, along with recommended corrections.

---

### 1. Syntax & Compilation Evaluation

* **Compilation Status**: **0 Syntax Errors**.
  * Running `javac -Xlint:all` across all three stages (`stage1/*.java`, `stage2/*.java`, `stage3/*.java`) compiles cleanly without any syntax errors, deprecation warnings, or unchecked type warnings.
  * Running the verified test flags (`--demo-victory` and `--demo-defeat`) produces the exact documented outputs and target results across all stages.

---

### 2. Operational & Configuration Mistakes

#### A. Batch Runner Scripts Package Path Syntax
* **Mistake**: In `runstage1.bat`, `runstage2.bat`, and `runstage3.bat`, the command executed is:
  ```bat
  java stage1/Main
  java stage2/Main
  java stage3/Main
  ```
  While modern Java runtimes (Java 11+) tolerate slash `/` notation in standard class loading mode, the canonical standard in Java for referencing packaged classes is dot notation (`java <package>.<ClassName>`). If executed with explicit classpaths or on certain older Windows JRE installations (Java 8), this can fail with `ClassNotFoundException` or `NoClassDefFoundError`.
* **Correction**: Change the execution commands in the `.bat` files to:
  ```bat
  @echo off
  java -cp . stage1.Main
  pause
  ```
  (and corresponding `stage2.Main` / `stage3.Main` for `runstage2.bat` and `runstage3.bat`).

#### B. Orphaned Compiled Class File in `stage1`
* **Mistake**: In `stage1/`, there exists an orphaned `Main$DemoUI.class` file tracked in git. Previously, `DemoUI` was an inner class of `Main`, but was refactored into its own top-level `DemoUI.java` file (producing `DemoUI.class`). Leaving `Main$DemoUI.class` causes clutter and confusion.
* **Correction**: Remove `stage1/Main$DemoUI.class` via `git rm stage1/Main$DemoUI.class`.

---

### 3. Logical, Structural & OOP Design Evaluation

#### A. Potential `NullPointerException` Risk on Arrival Schedule Out-of-Bounds Turns
* **Mistake**: In `GameMgr.java`:
  ```java
  private void processArrivals(int turn){
      Customer arrival = schedule.getScheduledCustomer(turn);
      if(arrival != null){
          restaurant.addCustomerToQueue(arrival);
          ...
      }
  }
  ```
  And in `Restaurant.java`:
  ```java
  public boolean addCustomerToQueue(Customer customer){
      if(customer == null || customerCount == customers.length){
          return false;
      }
      ...
      customers[customerCount] = customer;
      customerCount++;
      waitingQueue[waitingCount] = customer;
      waitingCount++;
      return true;
  }
  ```
  `customers` and `waitingQueue` have fixed array lengths of 6 (`new Customer[6]`). If turns or arrival schedules are extended beyond 6 customers, `addCustomerToQueue` silently drops additions or could cause `ArrayIndexOutOfBoundsException` if `waitingCount` reached length while `customerCount` did not.
* **Correction**: Guard array bounds explicitly and either use dynamic structures (`ArrayList<Customer>`) or enforce consistent capacity checks:
  ```java
  if (customer == null || customerCount >= customers.length || waitingCount >= waitingQueue.length) {
      return false;
  }
  ```

#### B. Direct Field Exposure in `Customer.java`
* **Mistake**: In `Customer.java`:
  ```java
  protected int customerId;
  ```
  The field `customerId` is declared `protected` despite having a public getter `getCustomerId()`. None of the subclasses (`RegularCustomer`, `VIPCustomer`, `CriticCustomer`) mutate or access `customerId` directly; they all pass it to `super(customerId)`.
* **Correction**: Change `protected int customerId;` to `private final int customerId;` in all three stages to uphold encapsulation and immutability.

#### C. Floating-Point Calculation in Average Satisfaction
* **Mistake**: In `Restaurant.java`:
  ```java
  public double getAveragePaidSatisfaction(){
      if(paidCustomerCount == 0){
          return 0;
      }
      return (double) totalPaidSatisfaction / paidCustomerCount;
  }
  ```
  And in `RestaurantUI.java`:
  ```java
  int hundredths = (int) (restaurant.getAveragePaidSatisfaction() * 100 + 0.5);
  int whole = hundredths / 100;
  int fraction = hundredths % 100;
  ```
  Converting an integer sum to `double`, multiplying by 100, adding 0.5, and casting back to `int` is susceptible to binary floating-point rounding inaccuracies (e.g., 74.40000000000002).
* **Correction**: Use pure integer arithmetic with integer rounding:
  ```java
  // Directly calculate rounded hundredths using integer math:
  int hundredths = (totalPaidSatisfaction * 100 + paidCustomerCount / 2) / paidCustomerCount;
  ```
  Or return a formatted string directly using `String.format(Locale.US, "%.2f", ...)`.

#### D. Scanner Resource Management & Console Re-prompts
* **Mistake**: In `RestaurantUI.java`:
  ```java
  protected int readInt(String prompt){
      ...
      if(sc.hasNext() == false){
          if(endOfInputReported == false){
              System.out.println("End of input: remaining decisions default to Wait.");
              endOfInputReported = true;
          }
          return 0;
      }
      ...
  }
  ```
  When standard input reaches EOF (or during batch redirection), `readInt()` returns `0`, but loops calling `readInt()` may repeat several prompts per turn across 18 turns, repeatedly calling `readInt()` and printing prompts even after `endOfInputReported` is true.
* **Correction**: Once `endOfInputReported` is true, immediately return `0` without attempting further reads or prompt printouts:
  ```java
  if (endOfInputReported) {
      return 0;
  }
  ```

---

### Summary
The project has **no syntax errors** and builds/runs successfully. The primary mistakes and improvements are:
1. **Batch script invocation syntax** (`java stageX/Main` $\rightarrow$ `java -cp . stageX.Main`).
2. **Clean up stale compiled artifacts** (`stage1/Main$DemoUI.class`).
3. **Encapsulation & robustness fixes** (make `customerId` `private final`, add bounds checks for `waitingQueue`, and avoid floating-point drift in satisfaction averaging).
