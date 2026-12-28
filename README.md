# Открытый реальный датасет: окружение MITRE ATT&CK Evaluations (APT29)

**Публичный репозиторий датасета:** https://github.com/shidot3m/mitre-apt29-attack-graph-dataset
(ссылка для цитирования в статье; файлы `infra.json`, `snapshot.sqlite`, `README.md`).

## Происхождение
- Источник топологии, IP-адресов, подсетей и образов ОС: публичный репозиторий
  https://github.com/scottbrumley/mitre-eval-apt29 (коммит `8c6f9735830b0f9c2376c515b6ca3215a3610c4d`, 2024-01-25) — открытая Terraform-репликация
  корпоративного окружения MITRE ATT&CK Evaluations (APT29).
- Файлы: `terraform/networks.tf`, `terraform/*.tf` (определения `libvirt_network` и `libvirt_domain`).
- Источники сведений об уязвимостях (реальные открытые данные, загружены 2026-12-28T08:45:53+00:00):
  NVD API 2.0 `https://services.nvd.nist.gov/rest/json/cves/2.0`, FIRST EPSS `https://epss.empiricalsecurity.com/epss_scores-current.csv.gz`, CISA KEV `https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json`.

## Состав
- Активов: 6 (3 сети: `snet-attacker` 192.168.0.0/24,
  `snet-corporate-warehouse` 10.0.0.0/24, `snet-branches` 10.0.1.0/24).
- ОС: Windows 10 22H2, Windows Server 2019, Ubuntu Server 22.04 (по образам в `volume_id`).
- CVE с CVSS v3.x по трём CPE: 11423; CPE-сопоставлений: 22554;
  строк EPSS: 434798; записей KEV: 1867 (каталог от 2026-12-23T17:48:01.4745Z).

## Явные допущения реконструкции
1. Хосты, IP, подсети и версии ОС — из опубликованной Terraform-описи без изменений.
2. Межсегментные связи и порты (`connections`) реконструированы по документированной
   трёхсегментной схеме окружения APT29; измерения трафика не проводились.
3. Критичность активов назначена экспертно по ролям хостов (NewYork — контроллер домена, 10;
   рабочие станции — 4…6; хосты сегмента атакующего — 2).
4. Учётные данные в открытой описи отсутствуют (`access: []`), поэтому переходы
   «использование учётных данных» в этом датасете не моделируются.
5. Уязвимости привязаны к уровню ОС: CVE для CPE операционной системы относятся
   к сервисам этого актива (порты SMB/RDP для Windows, SSH/HTTPS для Ubuntu).

## Воспроизведение
`uv run python scripts/build_real_dataset.py`
