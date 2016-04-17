The following script can be used, assuming ssh authentication has been setup:

    $ python donut.py --transfer build-script: SCRIPT_NAME.sh programs: PROGRAM1.PY ... data: data1 data2...

The default behaviour of the donut script is to initialize a workspace directory, which will contain all the programs and the program output, a data directory for all data, and a jobs directory for the build script and  job output.



Or SCP can be used

To transfer files from your computer to the server:

      $ scp example.txt username@server_hostname:/some/remote/directory 

To transfer files from the server to your computer:

     $ $ scp username@server_hostname:example.txt /some/local/directory      

An overview of how to use tools like winSCP or PuTTY can be found on the calcul quebec wiki [here](https://wiki.calculquebec.ca/w/Connecting_and_transferring_files#tab=tab2)