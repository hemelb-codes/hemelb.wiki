<!-- Name: working -->
<!-- Version: 2 -->
<!-- Author: mdavezac -->
RSDT-hosted Jenkins server
--------------------------------

RSDT hosts a jenkins server at http://development.rc.ucl.ac.uk/jenkins/. The hemelb jobs defined there are available to the heme-team for perusal.
Login is done using *github* credentials.
Please email rc-softdev@ucl.ac.uk with *github* credentials to add new users.


The jobs are generated automatically from the a set of yaml files living in .jenkins-rsd. The python project http://ci.openstack.org/jenkins-job-builder/ and its RSDT plugin (https://github.com/UCL/jenkjobs) describe how this work.
There is a specific job, called setup-jenkins-jobs-heme that can be built to (re-)generate the jobs described in the folder.
*Alternatively*, the jobs can be updated from a Heme repository as follows:

{{{!Bash
# install/upgrade JenkJobs and jenkins-job-builder
> pip install --upgrade git+https:///www.github.com/UCL/JenkJobs.git
# create/update jobs
> jenkins-jobs --conf /path/to/configfile.ini update /path/to/heme-repo/.jenkins-rsd [some-job-heme]
}}}

The configuration file tells jenkins-job-builder where to find and how to authenticate with the jenkins server. It goes something like this:

    [jenkins]
    user=mdavezac
    password= some token
    url=http://development.rc.ucl.ac.uk/jenkins/

The token can be obtained from jenkins under people/you/configure/show api token. Or email rc-softdev@ucl.ac.uk for help

Some caveats:

- all jobs must end with heme or hemelb
- jobs are under version control, so using the jenkins gui results in temporary changes only

