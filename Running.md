Run Plexorcist using the following command:

```bash
  ./plexorcist.py
```

You can also set Plexorcist to run as a cronjob, like so:

```bash
  crontab -e
```

Add a new line to the cronjob file

```bash
  0 */4 * * * /usr/bin/python3 /path/to/plexorcist/plexorcist.py
```

In the above example, Plexorcist will run at an interval of 4h.