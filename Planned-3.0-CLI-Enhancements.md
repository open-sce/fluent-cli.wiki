Prior to the 3.0 release, submitting commands with missing switches results in a Java stack trace getting printed to the screen. For example: the `domino job logs` command currently requires the jobId parameter to be specified as a name-value pair, e.g. `domino job logs jobId=12345`. When the jobId parameter is not supplied, the following is displayed:
```bash
mharnish@jachin:~/prj/fluent-cli/target$ ./domino-cli-3.0.0-SNAPSHOT-runner job logs
java.lang.RuntimeException: java.lang.NullPointerException: Missing the required parameter 'jobId' when calling 'job logs'.
	at com.ksm.domino.cli.command.AbstractDominoCommand.run(AbstractDominoCommand.java:58)
	at picocli.CommandLine.executeUserObject(CommandLine.java:2026)
	at picocli.CommandLine.access$1500(CommandLine.java:148)
	... etc etc
```

This is messy. Compare what happens when you omit the required `--name` switch from `domino user add-credentials github`, which was updated in the 2.x release to implement the preferred behavior:
```bash
mharnish@jachin:~/prj/fluent-cli/target$ ./domino-cli-3.0.0-SNAPSHOT-runner user add-credentials github 
Missing required option: '--name=<nameOption>'

Add GitHub credentials for the current user
Usage: domino user add-credentials github [-h] [-k=<apiKey>] -n=<nameOption>
       [-o=<outputFormat>] [-t=<timeoutSeconds>] [-u=<apiUrl>]
       ((--privateKey=<privateKey> [--passphrase=<passphrase>]) | --pat=<token>)
  -h, --help                Print usage help and exit.
  -k, --key=<apiKey>        Domino API Key.
  -n, --name=<nameOption>   The name of the new credential.
  -o, --output=<outputFormat>
                            Output format TEXT, JSON, XML
      --passphrase=<passphrase>
                            Private key passphrase
      --pat=<token>         Personal access token (PAT)
      --privateKey=<privateKey>
                            Private key file
  -t, --timeout=<timeoutSeconds>
                            Timeout in seconds waiting for Domino responses.
  -u, --url=<apiUrl>        Domino API URL.
```
Unlike the `job logs` command above, the `user add-credentials github` command:
- does not dump a messy stack trace to the screen
- prints the usage, and
- the usage includes an informative usage clause that:
        - includes switches inherited from its parent, e.g. `[-k=<apiKey>]` 
	- differentiates required parameters (e.g. `-name=<nameOption>`) from optional ones (e.g. `[-t=<timeoutSeconds>]`)
	- specifies two alternatives - passing in a private key or PAT - and indicates that one of them is required - but only one can be specified: `((--privateKey=<privateKey> [--passphrase=<passphrase>]) | --pat=<token>)`

**This is because the `user add-credentials github` command uses the built-in semantics of PicoCLI** to differentiate required options from optional ones (with defaults), and to specify option groups. The `job logs` command does not, and simply uses a set of name-value pairs. 

The 3.0 release should update commands to use PicoCLI to use the built-in semantics of PicoCLI to differentiate required from optional switches, and to use the `--switch value` format in preference to the `switch=value` format. Constrain the values of options, where appropriate, to a set of acceptable values. We ought not have to execute a full round-trip to Domino to find out that "`knsul`" is not an acceptable enumerated value for `job logs --logType` ([see here for acceptable values](https://domino.ksmpartners.com/assets/lib/swagger-ui/index.html?url=https://domino.ksmpartners.com/assets/swagger.json#/LogsWithProblemSuggestion/getLogsWithProblemSuggestions)) or that a non-numeric or negative value for `job logs --limit` is illegal; we can use PicoCLI to enforce this. 