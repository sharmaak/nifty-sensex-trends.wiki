On linux, how to setup a cron job which runs everyday at 4 PM 

To set up a cron job on Mint Linux (or any Linux distribution), you need to follow these steps:

Step 1: Open the terminal.

Step 2: Edit the crontab.

To edit the cron jobs for your user, use the following command:
````
bash crontab -e
````

If you're prompted to choose an editor, select one (e.g., nano or vim).

Step 3: Add the cron job.

To run a job every day at 4 PM, you need to specify the minute, hour, day, month, and day of the week in the crontab. For 4 PM every day, the entry would be:
````
0 16 * * * /path/to/your/script.sh
````
Explanation:
```
  0 → minute (0th minute of the hour)
  16 → hour (4 PM in 24-hour format)
  * → every day
  * → every month
  * → every day of the week
```

Make sure to replace /path/to/your/script.sh with the actual script or command you want to run.
Step 4: Save and exit.

    If using nano, press CTRL + O to write the file, then CTRL + X to exit.
    If using vim, press ESC, type :wq, and press Enter.

Step 5: Verify the cron job.

To verify that your cron job has been added, run:

````
bash crontab -l
````

This will list all the cron jobs for your user, including the one you just added.
Example:

If you want to run a Python script /home/user/myscript.py at 4 PM every day, your crontab entry would look like this:

````
0 16 * * * /usr/bin/python3 /home/user/myscript.py
````
