## Generating CSR used to activate SSL certificate
>**Note**: Generation of CSR should been done on the EC2 instance.

1) Locate a private key that is to be used to generate CSR with

    >To generate a new private key: `openssl genrsa -out private.key 2048`

2) Generate CSR using OpenSSL

    `openssl req -new -key [private_key] -out csr.pem`

    Follow the prompts and input the appropriate information for the certificate request.

3) Copy text generated in the `csr.pem` file and use that for the certificate activation for the website
where the SSL certificate was purchased from.

4) Submit SSl certificate.


## Creating CNAME record as a Domain Control Validation (DCV) method for SSL cert.
>For this case the domain to validate is from [namecheap.com](https://www.namecheap.com/), but the DNS is provided by the AWS Route53

On Route53,
1) Go to Hosted zone & select primary domain

2) Create a new record for that domain in Route53 by clicking 'Create record'

3) For the SSL cert., get the records to be used in created a CNAME record for the domain to validate. This includes:
    - Host address
    - Target address

4) Back in the 'Create record' in Route53, the 'Record name' should be the leading string of the host address prior to the domain you are validating.
    > Ex. For host address = 'XXXXX.domain.com', the leading string is 'XXXXX'

    For 'Record type', select 'CNAME'. <br>
    For 'Value', input the target address. <br>
    Leave other fields default.

5) Finish and click 'Create records'

## Check if CNAME record was created correctly

1) Visit [https://mxtoolbox.com/](https://mxtoolbox.com/)

2) Enter host address from earlier

3) Check that status, it should report 'DNS Record Published'

![dns](https://user-images.githubusercontent.com/44685680/156984591-3393a9d3-46ed-4fd7-a928-d88f5809fc07.PNG)

