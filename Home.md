Outline
This project is building on the work of [Wragge](https://github.com/wragge/trove-parliament-pressreleases)

### Setting up
Commands as entered.

(conda used, not pip)


* $ sudo apt-get install git-core
* $ sudo apt-get update
* $ sudo apt-get upgrade -y
* $ sudo apt-get install mongodb
* $ systemctl start mongodb
* $ systemctl stop mongodb
* $ mongod --version
* db version v3.2.11
* git version: 009580ad490190ba33d1c6253ebd8d91808923e4
* OpenSSL version: OpenSSL 1.0.2l  25 May 2017
* allocator: tcmalloc
* modules: none
* build environment:
*     distarch: x86_64
*     target_arch: x86_64

* $ mkdir programming
* $ cd programming/
* $ python --version
* Python 3.6.3 :: Anaconda, Inc.

* $ conda update conda
* $ conda create -n trove-pressreleases
* $ git clone https://github.com/wragge/trove-parliament-pressreleases
* Cloning into 'trove-parliament-pressreleases'...
* remote: Counting objects: 8779, done.
* remote: Total 8779 (delta 0), reused 0 (delta 0), pack-reused 8779
* Receiving objects: 100% (8779/8779), 53.05 MiB | 235.00 KiB/s, done.
* Resolving deltas: 100% (15/15), done.

* $ cd trove-parliament-pressreleases/

* $ conda install --file requirements.txt
* > didn't work...

* $ pip install -r requirements.txt