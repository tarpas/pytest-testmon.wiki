Try with readthedocs.org
------------------------

Example on how to use testmon with a sample django project.

    git clone https://github.com/rtfd/readthedocs.org.git 
    (cd readthedocs.org/; git reset --hard 5434369edf8834d9fe4)

    mkvirtualenv readthedocs
    pip install -e testmon
    pip install -e readthedocs.org
    cd readthedocs.org
    pip install -r pip_requirements.txt
    cd readthedocs
    #on mac you have to do
    export LC_ALL=en_US.UTF-8
    export LANG=en_US.UTF-8
    PYTHONPATH=.:$PYTHONPATH DJANGO_SETTINGS_MODULE=settings.test tmon.py

Then edit doc\_builder/environments.py and watch.

whoosh
---------------

Another example on a somewhat computationally intensive project. Not
using tmon.py but periodically running py.test --testmon .

    hg clone https://bitbucket.org/mchaput/whoosh
    cd whoosh
    hg update 2.5.x

    py.test --testmon # one test failing

    hg update 999cd5f # some changes, 2 tests failing
    py.test --testmon
