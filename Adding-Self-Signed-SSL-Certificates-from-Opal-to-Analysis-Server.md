To mitigate the chance of MITM attacks being made on analysts through impersonation of Study Opal Servers we ask that studies use SSL certificates to communicate using the HTTPS protocol.

Some studies may use certificates vetted by a CA, which is the preferable method, however this may not be the best option for some as this may cost money or is too difficult for study collaborators. In such an event we have to support them using self signed SSL certificates created in Opal.

Whilst this means that curl's VERIFYHOST directive will not work the VERIFYPEER option will in HTTPS connections made with the study servers (so DataSHIELD won't complain basically once we have the SSL-VERIFYHOST and -VERIFYPEER options set as default) in the future.

In order for this to work we have to add the public certificate issued by Opal to the stack of trusted SSL keys by adding them in and updating the CA-Certificates list inside the analysis machine.

