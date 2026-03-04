For clean testing, it is highly recommended that tests using the Firestore database be done on a test database. This can be achieved using the Firebase CLI along with the `useEmulator` method in the `DatabaseHandler` class.

## Running Emulated DB Tests

To run the tests, make sure to run the provided script before running them. The script will create an in-memory database, preventing any actions from affecting the database on the server (production).

```sh
$ ./db_emulator.sh
```

## Requirements

To run tests in this manner, it is required to install the Firebase CLI.

On MacOS this can be done through

```sh
$ brew install firebase-cli
```

Try running the script provided

```sh
$ ./db_emulator.sh
```

It will prompt you to log in to your Google account and use whichever account is linked to Firebase. 

You may also need to install a newer version of the JDK. This can be done as follows on MacOS.

```sh
$ brew install openjdk
$ sudo ln -sfn /opt/homebrew/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
```

Additionally, if you get an error about the JDK version, you may need to run:
```sh
 echo 'export PATH="/opt/homebrew/opt/openjdk/bin:$PATH"' >> /Users/<user>/.bash_profile
source ~/.bash_profile
```

After installing openjdk.