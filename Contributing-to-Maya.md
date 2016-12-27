## Setting up maya build/development environment

### Pre-requisites

- Linux Host ( say Ubuntu )
- Virtual Box 
- Vagrant
- Git
- Create a development folder ( say ~/github/openebs )

### Steps

In your linux host

```
mkdir -p ~/github/openebs
cd ~/github/openebs
git clone https://github.com/openebs/maya.git
cd maya
vagrant up
vagrant ssh
```

