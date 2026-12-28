# Panel para chatbot de WhatsApp

Panel web para administrar un chatbot de WhatsApp: muestra el código QR de vinculación y permite excluir contactos y grupos.

## Tecnologías

Next.js 15, React 19, MongoDB (Mongoose) y JWT.

## Configuración

Crea `chatbot/.env.local` con estas variables:

- `MONGODB_URI`: conexión a MongoDB
- `JWT_SECRET`: clave para firmar las sesiones
- `NEXT_PUBLIC_API_URL`: URL de la API del bot

La API del bot no está en este repositorio.

## Uso

Requiere Node.js 20 o superior.

```bash
cd chatbot
npm install
npm run dev
```

Abre http://localhost:3000. Para producción: `npm run build` y `npm start`.
