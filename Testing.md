# Backend

## Creating tests
Let's assume some tests need to be written for the functionality in `some_folder/some_file.py`.

Start by creating a `tests` folder in the same directory as the file that needs to be tested.
In this case that would be `some_folder/tests`.
By putting the tests in a separate folder the project structure has minimal clutter from all the test files while still keeping the tests as close as possible to the files of which they are testing functionality.

Now create a file for the tests to live, which in this case we'll call `test_some_file.py`. The name of the test file does not need to be the same as the file it is testing with an added `test_` prefix but doing this clearly indicates what is being tested inside of the file. Regardless of what the file is called, it must start with the `test_` prefix for pytest to recognize it as a file containing tests.

Now it's time to create some tests.

Creating a test is as simple as creating a regular function starting with the `test_` prefix in which to run the test.
The `test_` prefix is needed for pytest to recognize the function as a test file.

The test can be written as normal code inside of the test function, using standard python asserts.

### Database test
When pytest is detected the database will be an in-memory sqlite database rather than the postgres database. This is to ensure repeatability of tests.

When writing a test that uses database classes/functionality it is strongly recommended to mark the test with "clear-db" as follows:
```python
@pytest.mark.usesfixtures("clear-db")
def test_my_db_feature():
    ...
```
This will drop and recreate all tables from the 

## Running tests

The tests can be run in one of the following ways:

### GNU make
The tests can be run with GNU make from the project root by running:
```bash
make test
```

### Just
The tests can be run with the Just command runner by running:
```bash
just test
```
This can be done from the project root or any of it's sub-directories.

### Manually
The tests can be run manually from the project root by running:
```bash
pytest
```