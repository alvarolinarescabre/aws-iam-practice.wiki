# Práctica No. 4

- Creé un rol llamado **AsumeRoleIAM** que solamente permita la lectura únicamente de IAM
- Creé un nuevo grupo que contenga un nuevo usuario con el permiso: **AmazonEC2FullAccess**
- Creé otro permiso que permita asumir el rol **AsumeRoleIAM**
- En una ventana incógnita del navegador entre con el usuario creado y haga switch role del role **AsumeRoleIAM**
- Compruebe que puede listar los usuarios y grupos IAM
- Trate de crear una instancia EC2
- Regrese a la cuenta anterior y trate de crear una instancia EC2
- Eliminar todo