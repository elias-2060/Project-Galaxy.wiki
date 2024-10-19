# Class design

## Decorators
To aid in design and usability of SQLAlchemy ORM classes, the following decorators are available:

### Semi-Automatic session management with [`auto_session`]
[`auto_session`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/database/database_access.py

The [`auto_session`] decorator located in [`database_access.py`](https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/database/database_access.py) is designed to help with session management for the ORM classes.

#### Behaviour
The [`auto_session`] has the following behaviour:
- **Session Passthrough**

    If an existing session is provided it will always be used.

- **Instance Method Session Detection**

    If the function is an instance method it will try to use the session the instance is already in.

    ***Note**: An instance method is detected by the presence of `self` as the first parameter.
    An instance method with a different name than `self` as it's first parameter will not be detected.
    Conversely, a regular method with `self` as the first parameter will be incorrectly detected as an instance method.*

- **Instance Session Creation**

    If the function is an instance method which isn't in a session, a new session will be created for the duration of the function call and the instance will automatically be added to this session.

- **Session Creation**

    As a final fallback for non-instance methods a new session will be created for the duration of the function call.

#### Extra features
The [`auto_session`] has extra flags that allow for more control and extra features.

- `add_all` (default: `True`): If enabled all the [`auto_session`] will scan all function arguments and add any ORM instances it finds to the session before calling the function.
- `auto_commit` (default: `False`): If enabled the [`auto_session`] will commit the session after the wrapped function returns.

#### Usage
The [`auto_session`] can be used in two ways:

- As a decorator without extra arguments `@auto_session`.
In this case all extra features will have their default values.

- As a decorator with extra arguments `@auto_session(add_all=True, auto_commit=True, ...)`.
This form can be used if the default values for the extra features are not suited for the wrapped function.

If the session object is not needed inside the function but the automatic adding of objects or the auto commit is still desired the `session` argument can be left out. In this case the [`auto_session`] will still work as normal but not inject a session into the function arguments. If a `session=` argument is given to such a function the session will be used but filtered out from the function arguments.

#### Example

All examples will assume `User` and `Message` to be the following classes.

```python
class Message(Base):
    __tablename__ = "messages"

    id: Mapped[int] = mapped_column(primary_key=True)
    message: Mapped[str]
    user: Mapped[Optional[User]] = mapped_column(ForeignKey(User.name))

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)
    messages: Mapped[list[Message]] = relationship(back_populates=Message.user)
```

Example using manual session management:
```python
class User(Base):
    ...

    def add_message(self, msg: Message):
        # We need to manually create a session to use
        with DefaultSession() as session:
            # We also need to manually add both `self` and `msg` to the session
            session.add(self)
            session.add(msg)

            # Only now can we actually do what the functions actual purpose is
            self.messages.append(msg)
            session.commit()
        # If we want to be able to optionally pass an existing session this wil get even more complicated
```

This same example can be significantly simplified if we use [`auto_session`].
```python
class User(Base):
    ...

    @auto_session  # We use auto_session with default parameters
    def add_message(self, msg: Message, *, session: Session = None):
        # Note the ', *,' before the session parameter. This forces `session` to be passed as a keyword argument
        # This is required because the decorator does not detect a session passed as a positional argument
        # Now we only need to check if the user doesn't pass
        assert isinstance(session, Session), "session must be of type 'Session'"

        # Note that we didn't need to add `self` because `auto_session` will detect this method is an instance method and add it automatically
        # We also didn't need to add `msg` to the session either. This is because the `add_all` feature is enabled by default

        # Now we can immediately start doing what the function is actually meant to do 
        self.messages.append(msg)
        session.commit()
```

Making use of the `auto_commit` feature we can simplify this even further to:
```python
class User(Base):
    ...

    # With the `auto_commit` feature enabled, after `add_message` finishes the session will be committed automatically
    @auto_session(auto_commit=True)
    def add_message(self, msg: Message, *, session: Session = None):
        assert isinstance(session, Session), "session must be of type 'Session'"

        self.messages.append(msg)
```

### Factory-constructed default values with [`default_factory`]
[`default_factory`]: https://github.com/hendrik-de-bruyn/PPDB-Team-5/blob/main/database/database_access.py

The [`default_factory`] allows for factory-constructed default values for function parameters which are computed for every call to the function.

#### Usage
The function can be used as follows: `@default_factory(arg1=factory_function1, arg2=factory_function2, ...)`. When the decorated function is called the [`default_factory`] will user the factory functions to generate the provided arguments and pass them as keyword arguments.
If however the argument was already provided by caller the factory will not be used and the provided value will be passed through instead.

#### Example
```python
from uuid import UUID, uuid4

class User:
    id: UUID

    @default_factory(id=uuid4)
    def __init__(self, id: UUID = None):
        self.id = id
```