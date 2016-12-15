## Option One -- Continue to use Opal
Yup.  We can do this, and I think that we should.  The reason is that I think that it will be the quickest path to getting this done.  We can get fancy later, should we decide that is necessary.

### Web server
Any old web server will do.  I've got this thing running on my MacBook Pro using the built-in Apache server.  I think that nginx may also be a good choice.

### Opal service
I'm not exactly sure how this is setup currently at SDSC.  I'm not even sure how to set it up at all.  I do know that it's Java-based, and needs to run in a container.  I'd probably use Tomcat.  I don't know why this can't run on the same host as the HTTP server.

### Compute nodes
This is where it gets interesting.  There is something called [StarCluster](http://star.mit.edu/cluster/docs/latest/index.html#) that looks super groovy.  I haven't dug into it too much (yet).  I almost went so far as to get it setup over the weekend, but I didn't want to take any fun away from Nathan.  It looks like it's a software package that runs on a remote machine, and manipulates AWS for you to create an AWS Virtual Private Cloud, and then starts up the [Sun Grid Engine (SGE) plugin](http://star.mit.edu/cluster/docs/latest/plugins/sge.html#setting-the-number-of-slots-per-host).  I guess I didn't mention that part yet...

That's the part that will make this nice and easy.  Since StarCluster groks SGE, there should be a way to point Opal at it and it should "just work".

### Miscellany
* I suspect that we may be able to run the HTTP/Opal box(en) inside of the VPC that StarCluster creates for us
* Google turned up this little [nugget](https://sourceforge.net/p/opaltoolkit/mailman/message/33262652/)

## Option Two -- Use AWS Simple Queue Service (SQS)
Briefly, SQS is a queueing system wherein the receivers poll for work.  There are standard queues and FIFOs (I think the former will suffice), short and long polling (latter, methinks), with differing use cases and ramifications.  [RTFM](https://aws.amazon.com/sqs/).

SQS would essentially replace Opal.  Web server gets a job, it's plopped on the queue, and some code on the workhorse machines would suck on the queue and start jobs.  The _some code_ part would need to be written, as would the bit that writes to the queues.

Currently, all of the content is in the form of Python CGI scripts.  Yuk.  I'd probably want to rewrite that stuff as well.  Not only to publish jobs to the SQS, but also because somehow the results need to be accessed.  I have no idea how that currently works with Opal.

## Option Three -- Docker containers
I put this here because I'm essentially a Docker-fanboy (newly converted).  It actually seemed to make sense at one point, but now I'm not so sure.  So unsure in fact, that I'm going to stop typing before things get out of hand.  Steady on!