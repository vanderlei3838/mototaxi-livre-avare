# Mototáxi Livre Avaré — Rádio dos Mototaxistas 🏍️

Aplicativo **gratuito e de código aberto (MIT)** para os mototaxistas de Avaré/SP.

**Usar agora:** https://vanderlei3838.github.io/mototaxi-livre-avare/?v=5

## O que tem
- Canais de rádio: Geral Avaré, Mototáxi, Entregas, Bairros, Centro, Noite e Socorro
- Botão de falar (push-to-talk, até 30s) e texto em tempo real entre quem
  estiver online no mesmo canal (Supabase Realtime, plano gratuito)
- Mensagens rápidas, apagar a própria mensagem com botão grande
- 📸 Feed de fotos e vídeos: foto da câmera/galeria (comprimida no celular)
  e vídeo curto da galeria (até 2,5 MB), legenda, canal/bairro, curtir,
  comentar, apagar o seu, denunciar/esconder no aparelho — em tempo real
  pra quem estiver online; sem histórico no servidor
- Pedir corrida ou entrega pelo WhatsApp (origem, destino, localização no
  toque; preço combina direto, sem tabela inventada)
- Pontos de mototáxi e apoio no mapa, cadastrar ponto, patrocinador em destaque
- Alertas da rua (acidente, blitz, rua interditada), SOS com localização (190/193/192)
- Checklist da moto, manutenção com km, diário de corridas e ganhos
- Perfil apelido/moto/ponto, alertas no celular com preferência e teste de som
- Botão baixar/instalar (PWA, fora da Play Store)

## Honestidade
- **Código aberto não é offline:** o código é livre para ver, usar e melhorar,
  mas falar com outro mototaxista precisa de internet, igual WhatsApp.
- Sem histórico no servidor: só recebe quem estiver online no canal na hora.
- Sem cadastro e sem senha: o apelido é livre — confira quem está falando e
  nunca exponha dado de passageiro.
- Push com o app totalmente fechado: código pronto em `servidor/`
  (`push.sql` + `mototaxi-push.ts`); liga ao publicar tabela/função no Supabase.
- SOS do app não substitui 190, 193 e 192. Não use o celular pilotando.

## Rodar local
Sirva esta pasta com qualquer servidor estático, por exemplo:
`python3 -m http.server 8000` e abra http://localhost:8000

Licença MIT — veja `LICENSE`.
