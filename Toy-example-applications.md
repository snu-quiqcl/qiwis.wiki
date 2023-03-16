Several toy example applications are provided to demonstrate the basic features of `swift`.

# 1. Random number generator
## GUI - generator frame
- A combobox for selecting a database into which the generated number is saved
- A button for generating new number
## GUI - viewer frame
- A label for showing the current status (database updated, random number generated, etc.)
- A read-only spinbox showing the recently generated number
## Backend
- `generate() -> int`: Generate a random number and return it
- `save(num: int, db) -> bool`: Save the given number into the database

# 2. Logger
## GUI
- A read-only text field that prints out the log messages
## Backend
Not required.

# 3. Poller
## GUI
- A combobox for selecting a database into which the polled number is saved
- A spinbox for adjusting the polling period
- A label for showing the polled count (how many numbers have been polled): this will confidently show when the polling occurs
- A read-only spinbox showing the recently polled number
## Backend
- `poll() -> int`: Return a predictable number e.g. `time.time() % 100`
- `save(num: int, db) -> bool`: Save the given number into the database

# 4. Database manager
## GUI
- A list whose each row shows the database name, information (host address, etc.), and a button to remove the row from the list
- Line-edit(s) and a button to add a row (new database)
## Backend
Not required.

# 5. Data calculator
## GUI
- A combobox for selecting the database from which the value of 'A' is fetched
- A combobox for selecting the database from which the value of 'B' is fetched
- A label showing the sum of recently fetched 'A' and 'B', or an error message if something goes wrong
## Backend
- `read(db) -> int`: Read the given database and return the fetched number
