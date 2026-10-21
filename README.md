# TERBOMA SpA · Firma de correo

Assets públicos para la firma de correo de **TERBOMA SpA** (Compra y Venta de Bosques / Comercio Mayorista Maderas).
El logo se sirve mediante el CDN global de [jsDelivr](https://www.jsdelivr.com/).

## Estructura

```
.
├── assets/
│   └── logo-terboma.png   # Logo (185×240 px, se muestra a 80×104 para pantallas retina)
├── firma.html             # Firma HTML (tablas + estilos inline)
└── README.md
```

## URL del logo (CDN)

```
https://cdn.jsdelivr.net/gh/gastonlarap-a11y/terboma-firma@main/assets/logo-terboma.png
```

## Instalación de la firma

1. Abre `firma.html` en un navegador (Chrome/Safari).
2. Selecciona todo el contenido visible (`Cmd/Ctrl + A`) y cópialo (`Cmd/Ctrl + C`).
3. Pégalo en el editor de firmas del cliente:
   - **Gmail**: Configuración → Ver toda la configuración → General → Firma.
   - **Outlook (Web / Windows / Mac)**: Configuración → Correo → Redactar y responder → Firma de correo.
   - **Apple Mail**: Ajustes → Firmas → crea una firma, pega y **desmarca** "Usar siempre mi fuente predeterminada".

## Actualizar el logo

jsDelivr cachea los archivos de ramas (`@main`) hasta 7 días. Tras reemplazar `assets/logo-terboma.png` y hacer push, purga la caché:

```bash
curl https://purge.jsdelivr.net/gh/gastonlarap-a11y/terboma-firma@main/assets/logo-terboma.png
```

> Para una URL inmutable, crea un tag (`git tag v1.0.0 && git push --tags`) y usa `@v1.0.0` en lugar de `@main`.

## Contacto

- **M. Rodrigo Cordero N.** — Gerente General
- ✉ [bosquesymaderas@gmail.com](mailto:bosquesymaderas@gmail.com)
- ☎ [+56 9 6347 4804](https://wa.me/56963474804) (WhatsApp)
