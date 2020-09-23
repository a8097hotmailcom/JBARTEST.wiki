# Use Case
Given that the code is publicly accessible and ready for building, when someone wants to move, test, build, merge, deploy, smoke test it, the process shall be seamless and require less than twelve manual steps.

# Enabling Requirements
To achieve the above use case, the following components are required:
* Github account
* Jenkins
* Docker container
* Docker Hub account
* Ubantu
* Cloud-based infrastructure

# Annotations

I set up Jenkins on Docker on Ubuntu on a virtual machine on my laptop. At first I couldn't get the Jenkins Web GUI to always show when entering localhost:8080. I think my earlier installation of Jenkins became corrupted because I simply had to run the `sudo apt-get update` and `sudo apt-get install jenkins` commands, and it worked. Interestingly, I did not lose any of the jobs that I had created earlier.

One of these jobs is a pipeline that automatically pulls whatever is checked into a Github repository, builds it, and logs the results.

My next task is to clone my work so it could be used "turnkey" by me or someone else as a code delivery pipeline.

< Enter a log about the development experience here. >
 