For most datasets, new data is added regularly. For this type of datasets, it will be useful if there is a way to scan only the recently added files. Chlorine-hadoop mapreduce program has two options to enable this.

## Using scanfrom option

Here the caller needs to keep track of the time of the last scan and can specify it when invoking the scan.

### sample invocation

```
chlorine-hadoop.sh -i /data/csv_nohive -o /user/benoy/3 -q regular -scanfrom 1457910727081
```

## Using inc option

Here the program keeps track of the time-stamp in a file. The caller has to specify the path to the file. 

During the first run, the file may not be present. The program uses the default value of 0 as the timestamp and scan all the files under the input directory recursively.

Once the scan is successfully completed, the program stores the scan-start-time in the specified file. For next runs, the timestamp is read from the file and for each successful run, the file is updated with the new timestamp.

### Sample invocation

```
chlorine-hadoop.sh -i /data/csv_nohive -o /user/benoy/3 -q regular -inc <path-to-file>
```

The same command can be used every time and hence can be used in crontab.
