For clean testing, it is highly recommended that tests using the Firestore database be done on a test database. This can be achieved using the Firebase CLI along with the `useEmulator` method in the `DatabaseHandler` class.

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

It will prompt you to login to your google account, use whichever account you have your firebase linked to. 

You may also need to install a newer version of the JDK. This can be done as follows on MacOS.

```sh
$ brew install open-jdk
$ sudo ln -sfn /opt/homebrew/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
```