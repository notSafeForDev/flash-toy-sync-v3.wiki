## Development Overview

Two versions are being developed in parallel, the Actionscript 3.0 (AS3) version, and the Actionscript 2.0 (AS2). Actionscript is the programming language that is used for creating flash games, and either version can only run flash games written in the corresponding language. In order to keep feature parity and avoid rewriting the entire application twice, a core library have been made which provides the same functionality in both AS2 and AS3. A transpiler from AS3 to AS2 have also been made to make the porting process a lot less time consuming.

It requires [Node.js](https://nodejs.org/) in order to run the transpiler. You can use either the Current or LTS version.

If you're on windows, you can run the transpile.bat found in the root of the project.
You can also run the node script directly by opening command prompt/terminal, navigating to the root and run:
```sh
node transpile
```

When it comes to writing and debugging the code and compiling the project, [FlashDevelop](https://www.flashdevelop.org/) is recommended as it was made specifically for flash development.
For VSCode there is the [Actionscript & MXML](https://github.com/BowlerHatLLC/vscode-as3mxml) extension. (I haven't used it as I wasn't able to get it to work.)


&nbsp;

## Troubleshooting

### FlashDevelop

<details>
  <summary>It closes as soon as you open the program:</summary>
  Try opening a different script file through the folder.
</details>

<details>
  <summary>When attempting to test the project, it gives you an error: Exception: The process cannot access the file ... because it is being used by another process:</summary>
  This usually happens if you get an exception before the flash player opens.
  To fix it, end the flash player process through the task manager (windows) or activity monitor (mac).
</details>

<details>
  <summary>The flash player process doesn't appear in the task manager:</summary>
  Click the stop button near the test button.
</details>

<details>
  <summary>Logs doesn't appear in the output panel:</summary>
  Make sure that you have changed it from Release to Debug mode, at the top.
</details>