# Práctica No. 2

- Cambie el permiso del usuario **Auditor** para que **_solamente_** pueda utilizar EC2 en la región de Irlanda
- Compruebe los cambios

- Ejemplo:

```json
{
    "Version": "2012-10-17",
	"Statement": [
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
	]
}
```