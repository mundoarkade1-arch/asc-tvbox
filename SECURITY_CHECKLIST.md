# Checklist de segurança (auditoria de 06/12/2026)

Auditoria feita por leitura do código. O app NÃO foi compilado nem testado em aparelho nesta auditoria.

## Decisão de projeto (não mudar)
- `usesCleartextTraffic="true"`: obrigatório, porque servidores IPTV usam http. Não bloquear.
- O que é do próprio app (atualização, Supabase) usa só https, travado no código.

## Verificado no código (ok)
- Sem `Log.*`, `printStackTrace`, WebView ou JavaScript no app.
- `allowBackup="false"`; só a tela de login é exportada; o FileProvider não é exportado.
- Login cifrado com AES-GCM (Android Keystore); PIN parental com PBKDF2 + sal.
- Atualizador: só https, só o repositório do app, confere SHA-256, limite de tamanho, redirecionamentos limitados.
- Limites de tamanho, tempo e quantidade nas leituras de Xtream e M3U.
- Chave do Supabase é pública por desenho; a proteção está nas regras do banco (`supabase/hardening.sql`).
- Chaves de assinatura só nos Secrets do GitHub; `.gitignore` bloqueia keystore e segredos.
- SHA-1 só é usado para gerar nomes/identificadores internos, não para segurança.

## Pendências (decisão do dono, risco de quebrar se feito sem teste)
- `minifyEnabled false` no release: ligar R8 reduz o APK, mas precisa de regras e teste em aparelho.
- Se o Keystore do aparelho falhar, o login é guardado sem cifra (dentro da pasta privada do app). Alguns TV boxes têm Keystore defeituoso; mudar isso pode impedir o login neles.
- Actions do GitHub fixadas por versão (`@v4`), não por hash de commit.
- Sem testes automatizados no repositório.
- Teste em aparelhos reais (TV box fraco, Android 5 a 14) ainda não registrado.
