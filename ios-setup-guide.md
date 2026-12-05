# Cómo obtener el .ipa de Caza de Sombras en el Búnker con Codemagic

El proyecto ya incluye `capacitor.config.ts` y `codemagic.yaml` listos en la raíz.

## Pasos en Codemagic (sin Mac)
1. Sube este proyecto a un repositorio en **GitHub** (o GitLab/Bitbucket).
2. Entra en **codemagic.io**, inicia sesión con GitHub y pulsa **Add application**.
3. Selecciona tu repositorio y elige **Configuración desde `codemagic.yaml`**.
4. Elige uno de los dos flujos disponibles:
   - **Caza de Sombras · IPA Sin Firma (Sideloadly / AltStore)**: No requiere cuenta de pago de Apple Developer. Compila el binario nativo ARM64 en macOS y te entrega `CazaDeSombras-unsigned.ipa` listo para instalar con **AltStore** o **Sideloadly**.
   - **Caza de Sombras · IPA Firmado (Apple Developer)**: Usa tus certificados de Apple configurados en Codemagic para entregar un `.ipa` firmado directo.
5. Pulsa **Start new build** y al finalizar descarga el archivo **`.ipa`** desde la pestaña **Artifacts**.
