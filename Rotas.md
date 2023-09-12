# Rotas
## GET do código de autenticação de dois fatores   
### Por email
`GET: <url>/auth2fa/getEmail/<email>/<cod_2fa>`

### Por sms
`GET: <url>/auth2fa/getSMS/<sms>/<cod_2fa>`

## POST do código de autenticação de dois fatores
### Por email
`POST: <url>/auth2fa_email/<emailUser>`

### Por sms
`POST: <url>/auth2fa_sms/<number>`