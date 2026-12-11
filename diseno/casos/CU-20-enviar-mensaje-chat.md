---
tipo: caso
id: CU-20
nombre: Enviar un mensaje de chat
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-10, REQ D-21, REQ D-25, REQ D-26
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-12-08 (Claude de José: nombres de tipos en main d5ef255, que compila y pasa las 2,372 pruebas; prueba en vivo del 2026-12-04 en la bitácora 2026-12-08-jose); 2026-12-10 (Claude de Angel: espacios de Application tras partirlo por subfunción, D-305a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan Application.Tests y Host.Tests); 2026-12-10 (Claude de Angel: espacios tras partir el proyecto por subfunción, D-306a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan las pruebas de Client, Domain, Contracts, Application y Host)
---
# CU-20 · Enviar un mensaje de chat
Fuente: `requisitos-bastion/casos/CU-20-enviar-mensaje-chat.tex` (no se copia).

## Código
- `IChatService.SendMatchChatMessage`
- `Bastion.Contracts.Chat`
- `Bastion.Server.Host.Chat`
- `Bastion.Server.Application.Chat`
- `Bastion.Server.Application.Chat.MatchChat`
- `Bastion.Domain.Chat`
- `Bastion.Client.Networking.Chat`
- `Bastion.Client.Screens.MainMenu.Chat`
- `Bastion.Client.Screens.MainMenu.Chat.LobbyChat`
- `Bastion.Client.Screens.MainMenu.Chat.PrivateChat`
- `ChatRateLimiter`

## Nota
Desde el PR Arclyne/bastion#78 el límite de envío es una ráfaga: `ChatRateLimiter` deja mandar `ChatPolicy.MessageBurstSize` mensajes seguidos y repone uno cada `ChatPolicy.MessageRefillSeconds`. El mismo PR quitó las clases de chat que solo pasaban llamadas.

Canal de partida; el canal de sala no tiene operación; el chat de lobby y el privado no están en el caso (Q-07a). En el cliente, el envío del lobby y del privado pasa por `ModeratedChatViewModel.DeliverMessage` y tiene pruebas (D-083a); el de partida sigue en `MatchChatViewModel`.
