# Práctica No. 4

- Creé un rol llamado **IAMReadOnlyRole** que solamente permita la lectura de IAM
- Creé otro permiso que permita asumir el rol **IAMReadOnlyRole** llamado **AssumeRoleIAM**
- Creé un nuevo grupo que contenga un nuevo usuario con los permisos: **AmazonEC2FullAccess** y **AssumeRoleIAM**
- En una ventana incógnita del navegador entre con el usuario creado y haga **_switch role_** del role **IAMReadOnlyRole**
- Compruebe que puede listar los usuarios y grupos IAM
- Trate de crear una instancia EC2
- Regrese a la cuenta anterior y trate de crear una instancia EC2
- Eliminar todo