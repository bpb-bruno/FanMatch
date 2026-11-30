# Lógica equivalente em código

> **Isto é uma ilustração, não o código-fonte do projeto.**
> O FanMatch foi construído em plataforma no-code e não possui código autoral.
> O trecho abaixo mostra como as duas regras de acesso *seriam* escritas à mão,
> para que o repositório documente a lógica em vez da implementação.

As regras:

1. O escopo de descoberta define quem entra no conjunto de candidatos.
2. Uma conversa só é alcançável a partir de um like recíproco.

```ts
type Profile = {
  id: string;
  clubId: string;
  discoveryScope: "same_club" | "all_clubs";
};

type Like = { senderId: string; receiverId: string };

export function isEligible(candidate: Profile, viewer: Profile): boolean {
  if (candidate.id === viewer.id) return false;
  if (viewer.discoveryScope === "all_clubs") return true;
  return candidate.clubId === viewer.clubId;
}

export function candidatePool(all: Profile[], viewer: Profile): Profile[] {
  return all.filter((p) => isEligible(p, viewer));
}

export function hasMatch(a: string, b: string, likes: Like[]): boolean {
  const forward = likes.some((l) => l.senderId === a && l.receiverId === b);
  const backward = likes.some((l) => l.senderId === b && l.receiverId === a);
  return forward && backward;
}

export function canSendMessage(a: string, b: string, likes: Like[]): boolean {
  return hasMatch(a, b, likes);
}
```

Observe que `candidatePool` trata as duas regras de forma independente:
elegibilidade é um filtro de leitura, enquanto mensagem é uma verificação de
autorização. Mantê-las separadas é o que impede que uma mudança de escopo abra
uma conversa.
