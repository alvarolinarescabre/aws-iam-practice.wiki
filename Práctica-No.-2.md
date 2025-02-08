# Práctica No. 2

- Cambie el permiso del usuario **Auditor** para que **_solamente_** pueda utilizar EC2 en la región de Irlanda
- Compruebe los cambios

- Ejemplo:

```json
{
     "Effect": "Allow",
     "Action": [
        "ec2:*"
     ],
     "Resource": "*",
     "Condition": {
         "StringEquals": {
             "aws:RequestedRegion": "eu-west-1"
         }
     }
}
```