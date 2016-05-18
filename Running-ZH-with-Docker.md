# Running ZetaHunter with Docker

If you don't have Docker, follow the instructions to install it here:
[Mac](https://docs.docker.com/mac/),
[Linux](https://docs.docker.com/linux/),
[Windows](https://docs.docker.com/windows/).

*Note*: If you have Windows, running `ZetaHunter` with Docker may be your only option. ZH has *not* been tested on Windows.

## Linux

Check to make sure everything is working by typing

    $ docker info

*Note*: If you get the following error

    docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?

Try the following (replace `mooreryan` with your user name):

    sudo usermod -aG docker mooreryan

## Mac

### Start Docker

After installing Docker, opne the Launchpad and click the `Docker
Quickstart Terminal` icon.

### Download ZetaHunter Image

In the terminal window that opens, enter the following command

    $ docker pull mooreryan/zetahunter

to download the latest `ZetaHunter` Docker image to your computer.

*Note*: If you get the error

    Cannot connect to the Docker daemon. Is the docker daemon running on this host?

Run the following command

    $ eval "$(docker-machine env default)"

You might want to put this line in your `profile` or its equivalent.

*Note*: If you already have the `ZetaHunter` Docker image, this is
 only necessary to ensure you have the latest version of `ZetaHunter`.

### Get the [run_zeta_hunter](https://raw.githubusercontent.com/mooreryan/ZetaHunter/master/bin/run_zeta_hunter) script
Download
[this](https://raw.githubusercontent.com/mooreryan/ZetaHunter/master/bin/run_zeta_hunter)
perl script, and change the permissions to executable.

    $ \curl "https://raw.githubusercontent.com/mooreryan/ZetaHunter/master/bin/run_zeta_hunter" > ~/Downloads/run_zeta_hunter
    $ chmod 755 ~/Downloads/run_zeta_hunter

Move `run_zeta_hunter` to somewhere on your path.

    $ sudo mv ~/Downloads/run_zeta_hunter /usr/local/bin

Try it out!

    $ which run_zeta_hunter

should spit out

    /usr/local/bin/run_zeta_hunter

and

    $ run_zeta_hunter -h

will display the help banner.