# SPECTRUM PRO

Analisador de espectro de áudio no navegador, com 240 bandas logarítmicas entre 20 Hz e 20 kHz.

## Recursos
- Captura de áudio pelo microfone com permissão do navegador.
- Processamento local com Web Audio API / FFT (o áudio não é enviado nem gravado).
- Visualização de 240 bandas, escala em dBFS e indicação de pico.
- Controles de sensibilidade, suavização, congelar/retomar e parar.
- Interface responsiva e suporte básico a instalação como PWA/offline.

## Executar
Publique os arquivos em um host HTTPS (por exemplo, Cloudflare Pages). Abra o endereço e toque em **Iniciar microfone**. O navegador solicitará permissão de acesso ao microfone.

> A qualidade da medição depende do microfone, do controle automático de ganho do aparelho e do ambiente. Os valores são relativos em dBFS, não são um medidor SPL calibrado.
