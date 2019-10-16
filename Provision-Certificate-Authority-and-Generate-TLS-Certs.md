**Certificate Authority**

`# Create private key for CA`

`openssl genrsa -out ca.key 2048`
`# Create CSR using the private key`
`openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA" -out ca.csr`

`# Self sign the csr using its own private key`
`openssl x509 -req -in ca.csr -signkey ca.key -CAcreateserial  -out ca.crt -days 1000`

Client and Server Certificates

**Controller Manager Certificate:**

`openssl genrsa -out kube-controller-manager.key 2048`

`openssl req -new -key kube-controller-manager.key -subj "/CN=system:kube-controller-manager" -out kube-controller-manager.csr`

`openssl x509 -req -in kube-controller-manager.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out kube-controller-manager.crt -days 1000`

**Kube-Proxy Client Certificate:**

`openssl genrsa -out kube-proxy.key 2048`

`openssl req -new -key kube-proxy.key -subj "/CN=system:kube-proxy" -out kube-proxy.csr`

`openssl x509 -req -in kube-proxy.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out kube-proxy.crt -days 1000`

**Kube-Scheduler Client Certificate:**

`openssl genrsa -out kube-scheduler.key 2048`

`openssl req -new -key kube-scheduler.key -subj "/CN=system:kube-scheduler" -out kube-scheduler.csr`

`openssl x509 -req -in kube-scheduler.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out kube-scheduler.crt -days 1000`


**Kube-Api Server Certificate:**

Due to the alternative names, we need to generate this file for the kube-api server
`cat > openssl.cnf <<EOF`
`[req]`
`req_extensions = v3_req`
`distinguished_name = req_distinguished_name`
`[req_distinguished_name]`
`[ v3_req ]`
`basicConstraints = CA:FALSE`
`keyUsage = nonRepudiation, digitalSignature, keyEncipherment`
`subjectAltName = @alt_names`
`[alt_names]`
`DNS.1 = kubernetes`
`DNS.2 = kubernetes.default`
`DNS.3 = kubernetes.default.svc`
`DNS.4 = kubernetes.default.svc.cluster.local`
`IP.1 = 10.96.0.1`
`IP.2 = 10.57.167.51`
`IP.3 = 10.57.167.52`
`IP.4 = 10.57.167.53`
`IP.5 = 10.57.167.50`
`IP.6 = 127.0.0.1`
`EOF`

Now with the above file, generate the kube-api certificate-
openssl genrsa -out kube-apiserver.key 2048
openssl req -new -key kube-apiserver.key -subj "/CN=kube-apiserver" -out kube-apiserver.csr -config openssl.cnf
openssl x509 -req -in kube-apiserver.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out kube-apiserver.crt -extensions v3_req -extfile openssl.cnf -days 1000

ETCD Server Certificate:

cat > openssl-etcd.cnf <<EOF
[req]
req_extensions = v3_req
distinguished_name = req_distinguished_name
[req_distinguished_name]
[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names
[alt_names]
IP.1 = 10.57.168.51
IP.2 = 10.57.168.52
IP.3 = 10.57.168.53
IP.3 = 127.0.0.1
EOF

**Generate the certs for ETCD-**

`openssl genrsa -out etcd-server.key 2048`
`openssl req -new -key etcd-server.key -subj "/CN=etcd-server" -out etcd-server.csr -config openssl-etcd.cnf`
`openssl x509 -req -in etcd-server.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out etcd-server.crt -extensions v3_req -extfile openssl-etcd.cnf -days 1000`


**Service account key pair**

`openssl genrsa -out service-account.key 2048`
`openssl req -new -key service-account.key -subj "/CN=service-accounts" -out service-account.csr`
`openssl x509 -req -in service-account.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out service-account.crt -days 1000`


Finally - distribute the certificates to the proper servers:

`for instance in kube-m1 kube-m2 kube-m3; do`

`scp ca.crt ca.key kube-apiserver.key kube-apiserver.crt \`

    `service-account.key service-account.crt \`

    `etcd-server.key etcd-server.crt \`

    `${instance}:~/``done`