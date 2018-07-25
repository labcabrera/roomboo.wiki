Para activar el sistema hay que definir las siguientes propiedades de entorno:

----
ENV_MAIL_USERNAME
ENV_MAIL_PASSWORD
----

El módulo se puede activar y desactivar a través de la siguiente variable de configuración:

[source,yml]
----
app:
  env:
    mail:
      enabled: true
---

Las propiedades de envío que tenemos son:

[source,yml]
----
app:
  env:
    mail:
      smtp:
        username: ${ENV_MAIL_USERNAME:undefined}
        password: ${ENV_MAIL_PASSWORD:undefined}
        host: smtp.gmail.com
        port: 587
        debug: true

---
----