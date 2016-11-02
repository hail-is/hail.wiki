## Running Hail on the Urika-GX machine on loan to Broad

This machine is visible within the broad network, so it can be accessed by `ssh` from the Broad internal wireless or from the cluster login nodes `gold`, `silver`, and `platinum`.  Its name on the network is `cray1`.  Before you can access it, you need a separate username/password -- email BITS to get set up with these.  Just ask for "a Cray Urika account", and they'll set you up with the rest.

### Setup 
Once you've gotten access, there are a few things to do:

1. `ssh cray1` onto the machine.
2. Make a home directory on the lustre file system: `mkdir /mnt/lustre/<username>`.  This will be your unix working directory.
3. Add `/mnt/lustre/tpoterba/bin` to your bash path.  Do this by adding the following line to your `~/.bashrc` file: `export PATH=/mnt/lustre/tpoterba/bin:$PATH`.  Update your session with `source ~/.bashrc`.
4. Try running `hail` from the command line.  You should see a message like this:

```
[tpoterba@nid00014 tpoterba]$ hail
hail: fatal: no commands given
```
If you don't see this message, rerun the directions above or get in touch on our slack channel.

### Running on your data

This machine doesn't have access to the Broad file system, so you'll need to copy data over first.  Do this by logging on to one of the Broad login nodes, and using `scp`:

```
scp /humgen/working/<username>/BIG_DATASET.vcf.bgz cray1:/mnt/lustre/<username>/
```
**PLEASE DO NOT COPY VCF FILES TO HADOOP!**

Now you're ready to go!  Log back onto the Cray and run hail using:

```$ hail args...```

Import a vcf to a vds on hadoop using:

```$ hail importvcf file:///mnt/lustre/<username>/BIG_DATASET.vcf.bgz write -o /user/<username>/BIG_DATASET.vds```

To get a list of Hail commands, use -h. To get usage documentation for a command, e.g., read, use `$ hail read -h`.

Note: all file names refer to the Hadoop filesystem by default. To refer to a UNIX file, use file:///path/to/file, e.g. `file:///mnt/lustre/username/CADD.txt`