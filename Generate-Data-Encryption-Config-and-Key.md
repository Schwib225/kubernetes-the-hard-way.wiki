**The Encryption Key**

`ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)`


**The Encryption Config File**

Create a yaml file called encryption-config.yaml -

`cat > encryption-config.yaml <<EOF`
`kind: EncryptionConfig`
`apiVersion: v1`
`resources:`
  `- resources:`
      `- secrets`
    `providers:`
      `- aescbc:`
          `keys:`
            `- name: key1`
              `secret: ${ENCRYPTION_KEY}`
      `- identity: {}`
`EOF`


**Copy the new configuration file to each controller instance:**

`for instance in master-1 master-2; do`
  `scp encryption-config.yaml ${instance}:~/`
`done`
