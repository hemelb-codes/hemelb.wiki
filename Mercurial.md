Administering mercurial.

Access to mercurial on entropy is controlled by a repository on entropy. You must ask a sysadmin for access to this.

Once you have access, clone the repo with
<pre><code>
hg clone ssh://hg@entropy.chem.ucl.ac.uk/hgadmin
</code></pre>

Before editing the repo, it's best to ensure you have pulled and updated
{{
hg pull
hg update
}}}


The repo contains a file, `access.conf` that grants permissions to read or write repositories to the owners of various keys, stored in the `keys` directory.

Within `keys`, best practice is to create a single directory per user, named `firstname.lastname`, lower case. The administrator should place the user's **public** key in the directory and ensure it is added to the repo, e.g. `hg add keys/joe.bloggs/id_dsa.pub`

Then you should edit the `access.conf` file to grant that key the required permissions.

The format of the file is one entry per line with empty lines and comment lines beginning with a `#` being ignored.

An entry consists of:
<pre><code>
$PERMISSION repo=$REPONAME user=$USERNAME/*
</code></pre>
where:
`$PERMISSION` is either `read` or `write`;
`$REPONAME` is the name of the repository (e.g. `hemelb`); and,
`$USERNAME` is the name of the directory containing the user's key(s).

(Note that this actually grants the permission for the specified repo to all the keys matching the glob expression, but let's keep it simple)

The permissions are currently organised by repository - stick to this please.

For the hemelb repositories, they are then organised by the type of user

When you are finishing you must commit the changes to the repository and push them to entropy.
<pre><code>
hg commit -m 'Give $USER read/write access to $REPO'
hg push
</code></pre>


*Note:* we have found cases where "hg clone ssh://hg@entropy.chem.ucl.ac.uk/hemelb" doesn't work as symbolic links don't get followed for some reason. A workaround for this is to use "hg clone ssh://hg@entropy.chem.ucl.ac.uk/repos/hemelb" 
