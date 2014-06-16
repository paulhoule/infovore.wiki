My DSL connection has an a very slow upload speed and can take 15 minutes to upload the 10 MB Bakemono super JAR.

Like slow compiles,  this is a big waste of time.  It's worth starting a machine in AWS,  checking out,  deploying and building from there.  (For that matter,  we should have a continuous integration process as well because we all forget to add a file from time to time.)

Whatever machine we use,  the procedure for deploying the super JAR is

```
$ git clone https://github.com/paulhoule/infovore.git
$ cd infovore
$ mvn install
$ s3cmd put bakemono/target/bakemono-2.0-SNAPSHOT-job.jar s3://bakemono/ 
```

Note that `s3://bakemono/` is my own private bucket which at any given time could contain test articles.  Public releases of bakemono go to the `s3://bakemono-public/` directory where there is at least some effort to make sure it all works.