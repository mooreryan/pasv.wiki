## Docker image

The easiest way to get started with PASV is by using the [Docker image](https://hub.docker.com/r/mooreryan/pasv) we have created.

As long as you have [Docker installed](https://docs.docker.com/get-docker/) and running on your system (and [Perl](https://www.perl.org), but if you've got Docker running, then you've probably got Perl), you can use the [pasv_docker](https://github.com/mooreryan/pasv/blob/master/bin/pasv_docker) Perl script located in the [bin](https://github.com/mooreryan/pasv/tree/master/bin) directory of this repository instead of the Ruby program.

## From source

You will need to ensure you have a working Ruby interpreter and all of the dependencies satisfied before running PASV.

### Dependencies

#### Alignment software

You need to have some kind of multiple sequence alignment (MSA) software installed somewhere on your path. PASV supports [Clustal Omega](http://www.clustal.org/omega/) and [MAAFT](https://mafft.cbrc.jp/alignment/software/) out of the box, but any MSA software will work as long as it is on your path.

#### Ruby stuff

You need a [Ruby interpreter](https://www.ruby-lang.org/en/downloads/), at least version 2.  There are [lots of ways](https://www.ruby-lang.org/en/documentation/installation/) to install Ruby, but I generally use [rvm](https://rvm.io) to manage it.

In addition to [Bundler](https://bundler.io/), the [Gemfile](https://github.com/mooreryan/pasv/blob/master/Gemfile) has a list of all required Gems.  You will see how to install them below.

### Get the code

Use git to clone the git repository.

```
$ git clone https://github.com/mooreryan/pasv.git
```

or download a release from [here](https://github.com/mooreryan/pasv/releases).

### Get the needed RubyGems

First make sure you have bundler installed.

```
$ gem install bundler
```

Then, `cd` into the `pasv` directory and type `bundle install`, to install the dependencies.

If you want, you could move or symlink the `pasv` program to somewhere on your path.  Assuming `~/bin` is on your path and that you're in the PASV source directory, you could type

```
$ ln -s $PWD/pasv $HOME/bin
```

to create a symbolic link to the PASV executable.
