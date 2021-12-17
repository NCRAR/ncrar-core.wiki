Welcome to the NCRAR!

# General install instructions

For installing on a computer that is "non-networked", you will need to connect to the VA guest network, an OHSU network, or bring the computer home and connect to your home network to install the software. In theory, most of the software will work on a VA networked laptop, so you can do initial testing and development on a VA laptop if you want to minimize the hassle of not having a network connection in the booth. However, be cognizant of restrictions regarding networked computers and human subjects research.

First, install Anaconda Python. I highly recommend using Anaconda Python since it comes with a package manager, `conda`, that allows us to create separate Python environments. It greatly simplifies the process of managing multiple versions of a particular program on the computer. For example, we can have a stable version of ncrar-mypackage installed to a `ncrar-mypackage` environment and a development version of ncrar-mypackage installed to a `ncrar-mypackage-dev` environment.

Once you have installed Anaconda Python, open an Anaconda Prompt (a version of the standard Windows Command Prompt, but with the appropriate Anaconda Python programs included in the system path). Type the following to install Git.

    conda install git

At this point, you may need to [set up authentication with GitHub](Authenticating-against-Github) with [Github](https://github.com) if the repository you are installing from has been set to private.

Clone the repository for the software you are interested in. We'll use the `ncrar-mypackage` software as an example.

    cd %USERPROFILE%\Documents
    git clone git@github.com:NCRAR/ncrar-mypackage

You will now have a folder, `ncrar-mypackage`, under `c:\Users\<your account>\Documents`.

Now, create a standalone Python environment. All third-party libraries required by the program will be installed inside this environment (and will not affect any other environments on your computer). The `-n ncrar-mypackage` is the name of the environment you're creating. Be sure to double-check the README for the program you're installing. The command below may be slightly different:

    conda create -n ncrar-mypackage python=3

Be sure the new environment is activated:

    conda activate ncrar-mypackage

Now, CD to the folder where you cloned the `ncrar-mypackage` repository. 

    cd %USERPROFILE%\Documents

Be sure you're in the parent folder (i.e., the folder above the one containing setup.py).

    pip install -e .\ncrar-mypackage

This installs the source-code for the program (and should pull in dependencies from PyPI as needed). By using the `-e` flag, changes made to code under `ncrar-mypackage` will automatically be reflected the next time you run the program.

# Software and the Federal government

Generally all software produced with Federal support should be under a permissive open-source license. Unless there is a specific reason, the MIT license is a good one. For more detail regarding copyright, licensing, and open source software that's specific to the Federal government:

* [Everything a government attorney needs to know about open source software licensing](https://ben.balter.com/2014/10/08/open-source-licensing-for-government-attorneys/)
* [Department of Defense Open Source Software FAQ](https://dodcio.defense.gov/open-source-software-faq/)
