TODO:

Probably need to set up own CA to sign certificates then use these:

https://datacenteroverlords.com/2012/03/01/creating-your-own-ssl-certificate-authority/

At the moment having multiple self signed certificates added as described below doesnt work because curl like it that all Opal certificates hash to the same value - it can only deal with the first one.

OR the latest version of CURL seems OK


To mitigate the chance of MITM attacks being made on analysts through impersonation of Study Opal Servers we ask that studies use SSL certificates to communicate using the HTTPS protocol.

Some studies may use certificates vetted by a CA, which is the preferable method, however this may not be the best option for some as this may cost money or is too difficult for study collaborators. In such an event we have to support them using self signed SSL certificates created in Opal.

Whilst this means that curl's VERIFYHOST directive will not work the VERIFYPEER option will in HTTPS connections made with the study servers (so DataSHIELD won't complain basically once we have the SSL-VERIFYHOST and -VERIFYPEER options set as default) in the future.

In order for this to work we have to add the public certificate issued by Opal to the stack of trusted SSL keys by adding them in and updating the CA-Certificates list inside the analysis machine.

## Adding, Installing and Trusting the new Self-Signed Certificate

**Prerequisites:** OpenSSL 

We need to identify which directory the OPENSSL installation uses to store CA-Certificates

    openssl version -d

Assuming this is `/usr/lib/ssl` switch to this directory. List the directory contents. You should see a directory called “certs”.

    root@ubuntu:/usr/lib/ssl# ls -la
    total 24
    drwxr-xr-x  4 root root  4096 2009-04-24 14:37 .
    drwxr-xr-x 50 root root 12288 2009-04-24 17:56 ..
    lrwxrwxrwx  1 root root    14 2009-04-24 14:37 certs -> /etc/ssl/certs
    drwxr-xr-x  2 root root  4096 2009-04-24 14:37 engines
    ...

change to this directory
    
    cd certs

Running `ls -la` will show that all of the certificates listed here are SymLinks to the real location of the certificates

    root@ubuntu:/usr/lib/ssl/certs# ls -la
    total 648
    drwxr-xr-x 2 root root  16384 2009-06-24 12:32 .
    drwxr-xr-x 4 root root   4096 2009-04-24 14:39 ..
    lrwxrwxrwx 1 root root     26 2009-06-24 12:32 00673b5b.0 -> thawte_Primary_Root_CA.pem
    lrwxrwxrwx 1 root root     59 2009-06-24 12:32 2edf7016.0 -> Verisign_Class_1_Public_Primary_Certification_Authority.pem
    lrwxrwxrwx 1 root root     61 2009-06-24 12:32 thawte_Primary_Root_CA.pem -> /usr/share/ca-certificates/mozilla/thawte_Primary_Root_CA.crt
    ...

Change to the directory storing the real certificates. On Mica2 the command is:

    cd /usr/share/ca-certificates/mozilla/

Add the self signed certificate into this folder using administrative rights

    mv /path/to/certificate/<certName> /usr/share/ca-certificates/mozilla/<certName>

Change to the `/etc/` folder and using `sudo` rights edit the `ca-certificates.conf` and append the certificate filename to the list. Then notify all applications of the CA-certificate update using:

    sudo update-ca-certificates --fresh

Once completed one can check the address with curl in the terminal. Force the usage of the HTTPS protocol by prepending the URL with https://

    curl https://example.com





