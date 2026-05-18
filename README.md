<div align="center">

# PdcWarden

![Release](https://img.shields.io/github/v/release/crysscoder/pdc-warden?style=flat-square&label=release)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Paper](https://img.shields.io/badge/Paper-1.21.11-2ea44f?style=flat-square)
![Issues](https://img.shields.io/github/issues/crysscoder/pdc-warden?style=flat-square)

Paper-плагин с кастомным PDC-предметом Warden Core.

[Release](https://github.com/crysscoder/pdc-warden/releases/latest) · [Issues](https://github.com/crysscoder/pdc-warden/issues) · [CodeAdapter](https://codeadapter.ru)

</div>

## Что делает

- выдаёт Warden Core через `/wardenitem` или `/wi`
- ПКМ предметом призывает вардена
- игрок садится на вардена
- `W/S` двигают вардена по направлению взгляда
- ЛКМ верхом запускает луч вардена
- ПКМ верхом наносит AOE-урон по `LivingEntity`
- если слезть с вардена, он исчезает

## Версии

| Компонент | Версия |
| --- | --- |
| Plugin | `1.0.5` |
| Java | `21` |
| Paper | `1.21.11` |
| Paper API | `1.21.11-R0.1-SNAPSHOT` |

## Команды

- `/wardenitem`
- `/wi`

## Permission

- `pdcwarden.give`
- по умолчанию доступно `op`

## КД

- призыв: 30 сек
- луч: 2 сек
- AOE ПКМ: 5 сек
