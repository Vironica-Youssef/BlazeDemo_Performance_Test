# BlazeDemo Performance Testing with Apache JMeter

A practical performance testing project simulating an end-to-end flight booking journey on **BlazeDemo** (`blazedemo.com`) using **Apache JMeter**.

## Workflow Overview

1. **Recording User Journey:** Captured user actions through the GUI using the **BlazeMeter** extension—from opening the application to filling in booking details and confirming the reservation.
2. **Test Plan & Timers Configuration:** Refined the JMeter Test Plan and configured **Timers** between steps to simulate realistic think time for an everyday user interacting with the site.
3. **CLI Execution & Report Generation:** Executed the test plan via the **Command Line** (non-GUI mode) and generated the **JMeter HTML Dashboard Report**.
4. **Metrics & Dashboard Analysis:** Reviewed key performance indicators—including **Mean / Average Response Time**, **Median Response Time**, and **Response Time Percentiles**—inside a structured, easy-to-read dashboard to evaluate application behavior under load.

## Key Takeaway
> Don't guess whether an application can handle load—test it and rely on real data.

## Repository Contents

* `BlazeDemo_Performance_Test.jmx` — JMeter test plan covering the recorded booking flow and timers.
* `README.md` — Project documentation and execution notes.

## Running the Test (CLI)

Run JMeter in non-GUI mode and generate an HTML dashboard report:

```bash
jmeter -n -t BlazeDemo_Performance_Test.jmx -l results.jtl -e -o dashboard-report
