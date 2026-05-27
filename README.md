# Portal Web Comunitario - Red Mesh Local

Este proyecto contiene la infraestructura de despliegue, virtualización y código de la interfaz para el **Portal Web Comunitario** de una red mesh local. Su propósito principal es servir como hub interactivo para los usuarios de la red local, ofreciendo monitoreo en tiempo real, recursos compartidos, noticias comunitarias y formularios de colaboración.

## 🚀 Arquitectura del Proyecto

El proyecto está estructurado de manera modular en las siguientes tecnologías:
1. **Frontend (Portal Web)**: Construido con HTML5, CSS3 (con soporte dinámico para modo claro y oscuro mediante HSL) y JavaScript para la simulación en tiempo real de tráfico y métricas.
2. **Entorno Local (Docker Compose)**: Empaquetamiento ligero y preconfigurado con Nginx para correr el portal localmente en segundos.
3. **Automatización y Despliegue (Ansible)**: Recetas de automatización que aprovisionan e instalan Docker y levantan el portal web en una instancia remota de AWS EC2.

---

## 📁 Estructura del Directorio

```bash
portal-comunitario/
├── ansible/
│   ├── inventario.ini              # Configuración del host AWS de destino
│   └── playbook.yml                # Playbook de Ansible para aprovisionamiento y despliegue
├── docker/
│   └── docker-compose.yml          # Entorno local multi-contenedor (Nginx)
├── portal/
│   └── index.html                  # Código de la aplicación web principal
├── diagramas/                      # Directorio para esquemas y planos de red
├── evidencias/                     # Capturas de pantalla e imágenes de validación
└── .gitignore                      # Exclusión de archivos sensibles de Git
```

> [!CAUTION]
> **Seguridad**: Las claves privadas `.pem` utilizadas para la conexión SSH con las instancias EC2 deben guardarse de forma local y **nunca** subirse al repositorio de control de versiones. Están ignoradas globalmente en el `.gitignore`.

---

## 🛠️ Guía de Uso Rápido

### 1. Entorno de Desarrollo Local (Docker)

Navega a la carpeta de Docker y levanta el servicio local:

```bash
cd docker
docker-compose up -d
```
El portal estará accesible en tu navegador local en la dirección: [http://localhost](http://localhost).

Para detener el contenedor:
```bash
docker-compose down
```

### 2. Despliegue en Servidores Remotos (Ansible)

1. Coloca tu archivo de clave privada SSH (`portal-comunitario.pem`) en la carpeta `ansible/` con los permisos adecuados:
   ```bash
   chmod 400 ansible/portal-comunitario.pem
   ```
2. Modifica el archivo `ansible/inventario.ini` configurando la IP pública de tu servidor de AWS EC2.
3. Ejecuta el despliegue automático:
   ```bash
   cd ansible
   ansible-playbook -i inventario.ini playbook.yml
   ```

---

## 📄 Documentación en Formato Word

Se ha generado una documentación completa y formateada con el diseño corporativo del proyecto en la raíz del repositorio:
- [Documentacion_Portal_Comunitario.docx](./Documentacion_Portal_Comunitario.docx) *(Ignorado en Git por seguridad y control de peso de archivos).*

---

## 🤝 Contribución

1. Crea una rama para tu feature: `git checkout -b feature/nueva-funcionalidad`
2. Realiza tus cambios y haz commit: `git commit -m 'Añade nueva funcionalidad'`
3. Envía los cambios a la rama remota: `git push origin feature/nueva-funcionalidad`
