# Ferramenta de verificação de tela (Monitor Check)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [বাংলা](README.bn.md) · **Português** · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md)

Uma ferramenta HTML de arquivo único para verificar monitores, celulares e tablets **antes do fim do prazo de devolução**. Não exige instalação, conta ou solicitações externas; os resultados ficam apenas no navegador atual.

**▶ [Abrir o Monitor Check](https://euuuuuuan.github.io/monitor-check/)**

## Modos de teste

Troque a tela a verificar no topo da página. O progresso e as datas de cada modo são salvos separadamente.

- **Monitor de PC — 14 etapas:** pixels mortos, vazamento de luz, RGB e cores mistas, uniformidade de cinza, gradientes, grade, texto e movimento
- **Celular — 15 etapas:** padrões comuns mais preto OLED a 5%, guias de borda/recorte e grade de toque 12×18 para preencher
- **Seis verificações manuais por modo:** cabos, portas, USB-C PD, exterior, calor, garantia, multitoque, brilho, taxa variável, rotação, película e política de burn-in

No primeiro acesso, registros de PC do `monitor-check-v2` são migrados automaticamente para o modo PC do `monitor-check-v3`.

## Idiomas

O aplicativo e o README estão disponíveis em 13 idiomas. O aplicativo mantém o idioma escolhido. Se o idioma principal do navegador não for compatível, usa o primeiro compatível da lista de preferências. Árabe e urdu mudam toda a página para leitura da direita para a esquerda.

## O que o navegador pode e não pode verificar

O navegador pode medir ou auxiliar com tamanho da tela × `devicePixelRatio`, API de tela cheia, orientação, taxa aproximada e variação de quadros via `requestAnimationFrame`, além dos eventos que alcançam as 216 células da grade de toque. Em aparelhos com ponteiro grosso, a etapa é marcada automaticamente como correta quando todas as células respondem.

Uma página web no aparelho **não pode fotografar nem ler o painel físico**. Pixels mortos, vazamento, mura OLED, burn-in, desvio de cor e rastros reais exigem inspeção visual ou câmera/medidor externo calibrado. Uma célula vazia também pode ter sido pulada; percorra a grade novamente antes de declarar defeito.

## Como usar

1. Escolha **Monitor de PC** ou **Celular** e selecione um idioma.
2. Limpe a tela e desligue brilho automático, HDR, True Tone, Night Shift e ajustes semelhantes.
3. Aqueça o monitor por cerca de 20 minutos e use zoom de 100%.
4. Inicie o **teste em tela cheia** e marque cada padrão como correto ou problema.
5. No celular, preencha todas as células de toque e revise os espaços vazios.
6. Conclua as seis verificações, informe as datas e copie o relatório.

| Tecla | Ação |
|---|---|
| <kbd>→</kbd> / <kbd>Space</kbd> | Próxima tela |
| <kbd>←</kbd> | Tela anterior |
| <kbd>P</kbd> / <kbd>1</kbd> | Registrar correto e continuar |
| <kbd>F</kbd> / <kbd>2</kbd> | Registrar problema e continuar |
| <kbd>H</kbd> | Mostrar/ocultar instruções |
| <kbd>Esc</kbd> | Encerrar o teste |

O painel de instruções se oculta após quatro segundos para não cobrir o padrão. Selecione a tela para exibi-lo novamente.

## Principais recursos

- Resultados, verificações e datas separados para PC e celular
- Estados correto / problema / não aplicável e retomada da etapa pendente
- Data segura de decisão entre recebimento e prazo confirmado pelo vendedor
- Cartão de veredito e relatório copiável no idioma atual
- Teclado, toque, layout responsivo e alternativa à tela cheia
- Sem dependências, análises, fontes externas ou envio ao servidor

## Dados e uso offline

Idioma, modo, resultados e datas ficam apenas no `localStorage` do navegador atual. Baixe o repositório e abra `index.html` diretamente para uso offline.

```bash
python3 -m http.server 4173
```

## Licença

MIT
