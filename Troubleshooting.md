### Cuckoo FAQ
Cuckoo FAQ can be found [here](https://github.com/cuckoosandbox/cuckoo/blob/master/docs/book/src/faq/index.rst)

### Unable to bind result server error

At Cuckoo startup if you get an error message like this one::

    2014-01-07 18:42:12,686 [root] CRITICAL: CuckooCriticalError: Unable to bind result server on 192.168.56.1:2042: [Errno 99] Cannot assign requested address

It means that Cuckoo is unable to start the result server on the IP address written
in cuckoo.conf (or in machinery.conf if you are using the resultserver_ip option inside).
This usually happen when you start Cuckoo without bringing up the virtual interface associated
with the result server IP address.
You can bring it up manually, it depends from one virtualization software to another, but
if you don't know how to do, a good trick is to manually start and stop an analysis virtual
machine, this will bring virtual networking up.

In the case of VirtualBox the hostonly interface `vboxnet0` can be created as follows::

    # If the hostonly interface vboxnet0 does not exist already.
    $ VBoxManage hostonlyif create

    # Configure vboxnet0.
    $ VBoxManage hostonlyif ipconfig vboxnet0 --ip 192.168.56.1 --netmask 255.255.255.0