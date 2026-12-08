# Modificações locais

**Base:** [karelkryda/ha-samsung-ac-local](https://github.com/karelkryda/ha-samsung-ac-local)
versão 1.2.0, commit `107b2b9`.
**Fork:** [lucararqbr/ha-samsung-ac-local](https://github.com/lucararqbr/ha-samsung-ac-local).
**Testado com:** Home Assistant 2026.12.1.

## 08/12/2026

- `climate.py`: a entidade é criada mesmo que o ar não informe modo, ventilação,
  oscilação ou preset (antes dava `AttributeError` e a climate sumia).
- `climate.py`: usa os atributos `_attr_native_*` de temperatura. Os antigos
  deixam de funcionar no HA 2027.11.
- `api.py`: sem resposta, fecha a sessão DTLS e tenta uma vez com sessão nova.
- `api.py`: se o ar não responder nem à consulta de energia, a atualização falha
  e as entidades ficam indisponíveis.
- `api.py`: log de depuração `Raw swing data`.
- `api.py`: neste modelo, `temperature/current/0` e `temperature/desired/0`
  respondem `4.04`. A temperatura é lida e alterada por `temperatures/vs/0`.
- `hacs.json`: versão mínima do HA passa a 2026.12.0.
- `api.py`: a oscilação usa `wind/oscillation/vs/0` quando o ar não informa o modo
  em `wind/direction/vs/0`.
- `api.py`: sessão DTLS parada há mais de 10 s é trocada antes do próximo pedido,
  em vez de esperar 6 s sem resposta. Comando recusado pelo ar aparece no log.
- `climate.py`: predefinição "Conforto" (`DryComfort`) removida; não faz nada neste
  modelo.
- `translations/pt-BR.json`: nomes em português, iguais aos do SmartThings.

## Log de depuração

```yaml
logger:
  logs:
    custom_components.samsung_ac_local: debug
```
