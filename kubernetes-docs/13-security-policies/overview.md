## SSL Certificates

Without SSL/TLS certificate, a user sends the data in plan text and anyone can get that. 

There are two ways of encryption
- Symetric encryption
- Asymetric encryption

<b>Symetric encryption</b>

In this, data encrypted and decrypted with same key

<b> Asymetric encryption </b>

In this data is encrypted with public key and decrypted with private key

Private key will be at server side and public key is available publically. 

## Security

In kubernetes cluster there are multiple components which talk to each other. There is Administrator who manage the cluster, developer who develop and test the application on cluster, end users who access the application which is running on this cluster and third parties which connect with clusters. This all communication should be authenticated and secured.

There are following users who actively manages and use the clusters

Accounts:
- Admins (human)
- Developers (human)
- Bots such as other processes, services or other components (Service Accounts)

Kubernetes does not manage the user accounts.

Each request passes through kubeapi server. Before processing that request kubeapiserver authenticate that request and then process it.

There are different authentication mechanisim. Below are the mechanisim which can be used to authenticate
- Static Username and Password File
- Static Username and Token File
- Certificates
- Identity Services (third party authentication service like LDAP) 

<b>Method-1</b>

Authenticate based on the username and password

create a csv file and add password,user,userid,group

```
password123,user1,u0001,group1
password123,user2,u0002,group1
password123,user3,u0003,group2
```

modify kube-api-server's manifist file
```
vim /etc/kubernetes/manifests/kube-apiserver.yaml 
--basic-auth-file=user-details.csv
```
and restart the server

curl -v -k https://master-node-ip:6443/api/v1/pods -u "user1:password123"

<b>Method-2</b>

Authentication based on the token

user-token-details.csv
```
randomtoken:user1,u0001,group1
randomtoken2:user2,u0002,group2
```
modify kube-api-server's manifist file
vim /etc/kubernetes/manifests/kube-apiserver.yaml 

--token-auth-file=user-token-details.csv

and restart the server

curl -v -k https://master-node-ip:6443/api/v1/pods --header "Authorization: Bearer randomtoken"


---
<b>Method-3</b>

TLS certificates for cluster

kubernetes server certificates

- kube-apiserver
    - apiserver.crt
    - apiserver.key

- ETCD Server
    - etcdserver.crt
    - etcdserver.key

- Kubelet server
    - kubelet.crt
    - kubelet.key

Client Components/ Client Certificates


Clients are those componenets who talk to the kube-api-server like kube-scheduler, kube-proxy etc. Same way if kube-apiserver has to talk to any other componenets like etcd so here kube-apiserver is the client for etcd server. If kube-apiserver is the client for etcd, then it can use its previous apiserver.crt and apiserver.key to authenticate with etcd or it can generate specific certificates for etcd like apiserver-etcd-client.crt, apiserver-etcd-client.key. Same way kube-apiserver for kube-let. it can generate new certificates for kubelet like apiserver-kubelet-client.crt, apiserver-kubelet-client.key

- Admin Users
    - admin.crt
    - admin.key

As an Admin we have to access the kube-apiserver. so we need certificates for us

- Kube Scheduler
    - scheduler.crt
    - scheduler.key

Scheduler is the client for kube-apiserver. It just like who talks to kube-apiserver, so he needs to validate his identity with his own pairs of certificates which are above.

- kube controller manager
    - controller-manager.crt
    - controller-manager.key

kube controller manager is the client for kube-apiserver needs to talk to kube-apiserver

- kube proxy
    - kube-proxy.crt
    - kube-proxy.key

kube-proxy is the client for kube-apiserver



<b>How Certificates works in the browser.</b>

Certificate Authorities are verified and well known which provide the service to sign the certificate. The have different mechanisam to sign the certificate after Domain Validation.

They have their Public and Private keys. The Public key is embedded in the browsers. You can check those on below path in Chrome browser

`chrome://certificate-manager/crscerts`

Client Generate the SSL Certificate from the Certificate Authorities.

When a user access any domain which has SSL enabled, The browser has the public certificate of certificate Authorities, when webserver send the public key to the browser, browser has the mechanisam to validate it with the CA's Public key. 

Browser validate it with
- Validity:

    - The browser checks the issue date and expiration date to confirm the certificate is currently active and has not expired.
- Domain Match:

    - The browser compares the website's URL with the certificate's Common Name (CN) or Subject Alternative Name (SAN) to make sure they match.
- Issuer and Trust Chain:

    - The browser verifies that a recognized and trusted Certificate Authority (CA) signed the certificate, tracing the path back to a trusted root
- Digital Signature:

    - The browser uses cryptographic checks to validate the issuer's signature and ensure the certificate data has not been altered
- Revocation Status:

    - The browser checks if the certificate has been revoked by the CA using Certificate Revocation Lists (CRLs) or the Online Certificate Status Protocol (OCSP)

Note:

Any data encrypted with Private key can be decrypted with public key.

<b>Client-Server Authentication</b>

When a client connects with the Server, server request for the public from the Client. For that client has to generate its public and private keys. In that case, server must have the CA/root Public certificate who Signed the client certificates.

Below is the entire process

- Client generates a private key + public key.
- A CA (Certificate Authority) signs the client's public key and issues a client certificate.
- The client connects to the server.
- The server requests a client certificate during the TLS handshake.
- Client sends its client certificate — not normally the raw public key.
- Server verifies:
    - The certificate was signed by a trusted CA.
    - The certificate is valid/not expired.
    - The certificate identity/usage is acceptable.

---
## How to Generate SSL Certificates for K8s Cluster

There are many ways to generate the ssl certificate like
- EasyRSA
- OpenSSL
- CFSSL

Let's use Openssl

### Keys for CA

Generate the public and private key for Certificate Authority

<b>Generate Keys</b>

```
openssl genrsa -out ca.key 2048
```

<b>Certificate Signing Request</b>

```
openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA" -out ca.csr
```

<b>Sign the Certificate</b>

```
openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt
```

Now we will be using this key pair to sign the all other certificates

### Generate for Admin User

Admin user will use these certificate to authenticate with k8s cluster

<b>Generate Keys</b>

```
openssl genrsa -out admin.key 2048
```

<b>Certificate Signing Request</b>

```
openssl req -new -key admin.key -subj "/CN=kube-admin/O=system:masters" -out admin.csr
```

<b>Sign the Certificate</b>

```
openssl x509 -req -in admin.csr -CA ca.crt -CAkey ca.key -out admin.crt
```

### Generate for kube-scheduler

Kube scheduler is the component of control plan. It communicate with Kube-api server

<b>Generate Keys</b>

```
openssl genrsa -out scheduler.key 2048
```

<b>Certificate Signing Request</b>

```
openssl req -new -key scheduler.key -subj "/CN=kube-scheduler" -out scheduler.csr
```

<b>Sign the Certificate</b>

```
openssl x509 -req -in scheduler.csr -CA ca.crt -CAkey ca.key -out scheduler.crt
```


### Generate for Kube-controller Manager

Controller Manager is the component of control plan. It communicate with Kube-api server

<b>Generate Keys</b>

```
openssl genrsa -out controller-manager.key 2048
```

<b>Certificate Signing Request</b>

```
openssl req -new -key controller-manager.key -subj "/CN=kube-controller-manager" -out controller-manager.csr
```

<b>Sign the Certificate</b>

```
openssl x509 -req -in controller-manager.csr -CA ca.crt -CAkey ca.key -out controller-manager.crt
```

### Generate for Kube-proxy

Kube Proxy is the component of worker node. It communicate with Kube-api server

<b>Generate Keys</b>

```
openssl genrsa -out kube-proxy.key 2048
```

<b>Certificate Signing Request</b>

```
openssl req -new -key kube-proxy.key -subj "/CN=kube-proxy" -out kube-proxy.csr
```

<b>Sign the Certificate</b>

```
openssl x509 -req -in kube-proxy.csr -CA ca.crt -CAkey ca.key -out kube-proxy.crt
```

#### How to use these certificates

For example admin user has to call the API server so he will use his certificates.

```
curl https://kube-apiserver:6443/api/v1/pods --key admin.key --cert admin.crt --cacert ca.crt
```


For Cleint to validate the certificates sent by the server and vice versa, they all need the copy of public certificate of certificate authority which already installed in the user's browsers

Similerly, in kubernetes, for each components to verify each other they all need the copy of CA's the root certificate which we have generated in step1. So while configuring the client/server we have to specify the path of root certificate of certificate authority which is ca.crt


### Generate for Server side components

#### Generate for ETCD

Kube Proxy is the component of worker node. It communicate with Kube-api server

<b>Generate Keys</b>

```
openssl genrsa -out kube-proxy.key 2048
```

<b>Certificate Signing Request</b>

```
openssl req -new -key kube-proxy.key -subj "/CN=kube-proxy" -out kube-proxy.csr
```

<b>Sign the Certificate</b>

```
openssl x509 -req -in kube-proxy.csr -CA ca.crt -CAkey ca.key -out kube-proxy.crt
```