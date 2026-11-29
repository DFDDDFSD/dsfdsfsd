Сборка: GitHub Actions (вкладка Actions -> Artifacts) или mvn clean package. Нужна Java 21.
Требуется: Paper 1.21.11, Vault + плагин экономики (EssentialsX).
ВАЖНО: удалите старые plugins/SettlementPlugin/config.yml и quests.yml, чтобы создались новые.

Игроки: /pos (меню), /pos shop, /pos home, /pos rewards, /pos top
Права участников: /pos -> Участники -> клик по игроку (только глава).
Админы: /pos admin quests|addquest|removequest|setamount|setlevel|raid|raidtimer|reload
Право settlement.bypass обходит защиту территорий (по умолчанию у оператора).
