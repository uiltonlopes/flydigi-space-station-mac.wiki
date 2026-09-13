# Guia rápido em português

**Instalar:** baixe o `.dmg` na página de [Releases](https://github.com/uiltonlopes/flydigi-space-station-mac/releases), abra e arraste o **Space Station** para a pasta **Applications** ao lado. O app é assinado e notarizado pela Apple.

**Helper:** com o controle em XInput (padrão), vá em **Ajustes → Helper privilegiado → Instalar** e autorize o **SpaceStationHelper** em *Itens de Início e Extensões*. Só uma vez. Se o app disser que o macOS não iniciou o helper, use **Reparar helper** na mesma seção. Se não resolver, rode `sfltool resetbtm` no Terminal, reinicie o Mac e instale o helper de novo. Esse reset apaga as aprovações de segundo plano de todos os apps, então outros apps podem pedir de novo.

**Modos USB:** XInput é o que os jogos esperam e o único que envia animações para a tela. DInput dispensa o helper, mostra os paddles ao vivo e é necessário para mapear botões como teclado ou mouse. Troque na linha **Modo** do cartão do dispositivo.

**Perfis:** o controle guarda quatro. Edite, e quando algo mudar aparece **Aplicar** (⌘S). A luz aplica na hora.

**Teclado e mouse:** Ajustes → Teclado e mouse → Permitir (Acessibilidade), controle em DInput, e então Botões → Especial, Analógicos → Mapeamento, Giroscópio → Mouse.

**Códigos de compartilhamento:** menu do perfil → Compartilhar como código… / Importar de um código…. Funcionam com o Space Station do Windows.

**Firmware:** Ajustes → Atualização de firmware, com cabo e bateria acima de 40 %.

**Problemas:** exporte o log em Ajustes → Log e abra uma issue. O app é em inglês e português; troque em Ajustes → Idioma.
