# CRIS Map — protótipo 0.1

Extensão experimental do Owlbear Rodeo que usa um **marcador travado na cena** como referência para apresentar um **popover individual com o C.R.I.S.** A ficha não é um item HTML real da cena: seu popover acompanha as coordenadas do marcador enquanto está totalmente visível.

## Instalação

1. Publicar a branch `main` como GitHub Pages em **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**.
2. Aguardar a publicação e instalar no Owlbear: `https://eltopen.github.io/cris-map/manifest.json`.
3. Abrir uma cena. O GM usa **Criar / reposicionar marcador** para colocar o retângulo no centro da câmera, podendo especificar largura e altura.
4. Cada pessoa pode informar seu endereço individual do C.R.I.S. no menu da extensão. Se não informar, abre a página inicial do C.R.I.S.
5. **Mostrar / ocultar meu painel** controla o painel apenas do usuário local.

## Limitações conhecidas

- Não existe um iframe interativo nativo como item do mapa no SDK. O comportamento é simulado por um popover do Owlbear.
- O popover pode piscar ou recarregar ao mover a câmera porque é reposicionado via API.
- O painel só aparece quando todo o marcador está visível na tela; se estiver parcialmente fora, ele se oculta.
- O popover captura cliques sobre sua própria área, mas não fora dela.
- O login e as permissões das fichas continuam sob responsabilidade do C.R.I.S. Não há sincronização de dados nem vinculação de usuários nesta versão.
- O tamanho da tela interna é mantido em layout desktop por escala CSS; alguns elementos podem ficar pequenos.
- Código publicado para teste; compatibilidade com o runtime do Owlbear ainda não validada em uma sala real.

A extensão `cris-floating` não foi alterada.
