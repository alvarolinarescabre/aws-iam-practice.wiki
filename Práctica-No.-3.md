# Práctica No. 3

- Creé un rol que liste los usuario de IAM con el permiso **IAMReadOnlyAccess**
- Creé un ASG de 1 instancia mínima, 2 deseadas y 4 máximas y asociando el rol anteriormente creado
- Entre en una de las instancias y ejecute el siguiente comando: **aws iam list-users**, esto _**SIN ejecutar aws configure**_
- Elimine todo