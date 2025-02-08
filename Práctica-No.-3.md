# Práctica No. 3

- Creé un política llamado **EC2ReadOnlyRole** que solamente permita la lectura de EC2

```json
{ 
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "iam:ListRoles",
        "sts:AssumeRole"
      ],
      "Resource": "*"
    }
  ]
}
```
<br />

- Creé otro permiso que permita asumir el rol **EC2ReadOnlyRole** llamado **AssumeRoleIAM**
```json
{ 
  "Version": "2012-10-17",
  "Statement": {
    "Effect": "Allow",
    "Principal": {
      "AWS": "<tu-numero-de-cuenta-de-aws>"
    },
    "Action": "sts:AssumeRole"
  }
}
```
<br />

- Creé un nuevo grupo que contenga un nuevo usuario con los permisos: **AmazonS3FullAccess** y **AssumeRoleIAM**
- En una ventana incógnita del navegador entre con el usuario creado y haga **_switch role_** del role **EC2ReadOnlyRole**
- Trate de crear una instancia EC2
- Ahora trate de crear un bucket S3
- Regresé al rol anterior
- Eliminar todo