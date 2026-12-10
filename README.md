# DayPlanner

A Java desktop schedule manager for tracking, scheduling and searching daily activities, built with Swing and a custom plain-text save format.

## The assignment

DayPlanner is a university object-oriented programming project (CIS 2430, University of Guelph) that grew over a series of 3 assignments. The task was to design and build a schedule management tool that lets a user record and search three categories of daily activities:

* Home activities: chores, grocery runs, studying at home.
* School activities: lectures, labs, campus meetings.
* Other activities: anything outside home and school, such as doctor visits or gym workouts. These additionally require a location.

Each activity has a title, a starting time, an ending time and an optional comment. Users can add activities, search them by category, title keywords and time range, and have their schedule saved between sessions. The assignment emphasised class design, inheritance and polymorphism, class invariants, exception handling, defensive copying, file persistence, a graphical interface, and a documented automatic test plan.

## Highlighted technical features

* Object-oriented design
    * **Abstract** Activity base class with HomeActivity, SchoolActivity and OtherActivity subclasses, using **inheritance** and **polymorphism** instead of instanceof checks.
    * **Defensive copying** through an abstract copy() method, so ActivityList stores and returns copies and never leaks internal state (**encapsulation**).
    * Strict **class invariants** (non-blank titles, non-null timestamps, start strictly before end, mandatory location for OtherActivity) enforced in constructors and mutators with **IllegalArgumentException**.
    * Time class with minute precision that validates ranges, month lengths and **leap years**, and implements **Comparable** with the standard NullPointerException and ClassCastException contract.

* Data structures and search
    * ActivityList extends **AbstractList** and wraps an **ArrayList**, with a **HashMap title index** mapping lower-case keywords to list positions.
    * Whole-word, case-insensitive, order-independent **keyword search** that intersects index positions before applying category filters.
    * Open-ended or bounded **time range filtering**.

* Persistence
    * Custom **serialization** format called **RAS** (Readable Activity Serial), with parsing and writing in RasParser and field **sanitization** for commas and angle brackets.
    * Dedicated **custom exception** (RasException) for serialization and deserialization failures.

* User interface and error handling
    * **Java Swing** GUI in a single JFrame using **CardLayout** and a menu bar, with a dynamic location field, text-only reset and scrollable message areas.
    * Save-on-quit confirmation dialog that also guards the window close button via **WindowAdapter**.
    * **Input validation** and **exception handling** throughout, including an Input wrapper around Scanner that recovers from malformed input by re-prompting.

* Testing and build tooling
    * **Automated testing**: a Tester covering **38 test cases** for parsing, time validation, title index behaviour, search filters, persistence, exceptions, polymorphism and defensive copying.
    * **Makefile** build automation for compiling, running tests, generating **Javadoc**, building an executable **JAR** and packaging a submission archive.
    * **CI/CD**: a **GitHub Actions** workflow that generates Javadoc and deploys it to **GitHub Pages** on every push to main.

# Repo structure

| Directory | Description |
| --- | --- |
| `bin/` | Compiled Java bytecode and executable JAR |
| `dat/` | User data folder containing `.ras` data files |
| `docs/` | Generated Javadoc HTML documentation |
| `src/` | Java source code organized under the `dayplanner` package |

# User guide

All commands are automated via Makefile, so execute the proper command in the root directory (the directory that contains this `README.md`)

```shell
make               # Build everything (compile classes,
                   # generate javadoc, build JAR)

make compile       # Compile source files to bin/
make jar           # Compile and package jar
make docs          # Generate HTML javadoc in docs/

make test          # Compile and run the Tester
make zip NAME=foo  # Build everything and generate a
                   # foo.tar.gz archive for submission

make clean         # Remove generated bin/ and docs/ folders
```

## Executing

It is recommended to compile the entire project with `make all`, then an executable JAR file named `DayPlanner.jar` will be generated, you can execute the JAR from the terminal:

```shell
java -jar bin/DayPlanner.jar <data file name>
```

The data file is saved in the `dat` directory. A sample data file called `sampleData.ras` is included. To load this example file, execute the JAR from the terminal:

```shell
java -jar bin/DayPlanner.jar sampleData.ras
```

# Serialization

RAS (**Readable Activity Serial**) is a custom human-readable text format used to persist Activities and ActivityLists between program executions. There are several aspects to the RAS format:

<ul>
<li>Methods in each instance class (Activities, Time, etc.) that convert the class into a RAS representation string.</li>
<li>Methods in each instance class that construct a new instance from a RAS representation string.</li>
<li>String sanitization/desanitization so that commas and angled brackets can be used in String fields.
<li><code>.RAS</code> files, which follow the format:

```
<entry...>
<entry...>
<entry...>
```

where each `<entry...>` is enclosed in angle brackets with comma-separated fields:

1. `String` denoting the activity type (`HomeActivity`, `SchoolActivity`, or `OtherActivity`).
2. `String` denoting the activity title.
3. `String` denoting the starting time (`YYYY/MM/DD HH:MM`).
4. `String` denoting the ending time (`YYYY/MM/DD HH:MM`).
5. `String` denoting the comment (or `NIL` if no comment was provided).
6. `String` denoting the location (only present for `OtherActivity`).</li>
</ul>

# Future Improvements

If I had additional time to extend the project further, I would implement several features to resolve the downsides listed above:

1. Add the ability to remove and edit existing activities.
1. Add a GUI with a weekly/monthly timetable with drag-and-drop scheduling.
1. Warn the user when an activity's time range conflicts with an existing activity in any category.
1. Support recurrence rules (e.g., weekly lectures or daily gym sessions) without manual repetition like other scheduling apps.
1. Utilize a professional Java build system like Maven (which I've used before; we weren't permitted to use them for this assignment.)

# Tester

A tester program is included to verify all of the test cases. To compile and run the test suite run

```shell
make test
```

The tester will automatically run all test cases, and report results.