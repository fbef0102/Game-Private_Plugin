# Description | 內容
(Multi-feature version) shoot teammate = shoot yourself

> __Note__ <br/>
This plugin is private, Please contact [me](/#私人插件列表-private-plugins-list)<br/>
此為私人插件, 請聯繫[本人](/#私人插件列表-private-plugins-list)

* Apply to | 適用於
	```
	L4D1
	L4D2
	```

* <details><summary>How does it work?</summary>

	* Immune every friendly fire damage or reflict to attacker, see [data/anti-friendly_fire_V2.cfg](data/anti-friendly_fire_V2.cfg)
		* Manual in this file, click for more details...
	* Announce total ff damage after 1 second
	* Immune FF damage when victim or attacker crouches like Back 4 Blood, see data/anti-friendly_fire_V2.cfg
	* 🟥 Do not use with other plugin which modify friendly fire damage.
</details>

* Require | 必要安裝
	1. [left4dhooks](https://forums.alliedmods.net/showthread.php?t=321696)
	2. [[INC] Multi Colors](https://github.com/fbef0102/L4D1_2-Plugins/releases/tag/Multi-Colors)

* Directory Structure | 檔案結構
	```php
    /
    ├── data/
    │   └── anti-friendly_fire_V2.cfg         # Set ff damage | 設置友傷
    ├── plugins/
    │   └── anti-friendly_fire_V2.smx         # Compiled plugin | 已編譯的插件
    ├── scripting/
    │   └── anti-friendly_fire_V2.sp          # Source code | 源碼
    └── translations/
        └── anti-friendly_fire_V2.phrases.txt # Multi-language translation | 翻譯多國語言
    ```

* <details><summary>Related Plugin | 相關插件</summary>
	
	1. [anti-friendly_fire](https://github.com/fbef0102/L4D1_2-Plugins/tree/master/anti-friendly_fire): (Simple version) shoot your teammate = shoot yourself
		* 反傷插件，簡單版
	2. [anti-friendly_fire_RPG](/L4D_插件/Anti_Griefer_防惡意路人/anti-friendly_fire_RPG): (Multi-feature version + Counter Limit) shoot teammate = shoot yourself
		* 反傷插件，多功能版本+計數器
</details>

* <details><summary>ConVar | 指令</summary>

	* cfg/sourcemod/anti-friendly_fire_V2.cfg
		```php
		// [1=Enable, 0=Disable]
		anti-friendly_fire_V2_enable "1"

		// Changes how ff announce displays FF damage. (0: Off, 1:In chat; 2: In Hint Box; 3: In center text)
		anti-friendly_fire_V2_announce_type "1"

		// Cfg file should this plugin read for settings
		// Default: data/anti-friendly_fire_V2.cfg
		anti-friendly_fire_V2_read_data "data/anti-friendly_fire_V2.cfg"
		```
</details>

* <details><summary>Changelog | 版本日誌</summary>

	* v2.6 (2026-12-4)
		* Update data, add keyvalue "RealPlayer", "SurvivorBot", "Self"
		* Remake code

	* v2.5 (2026-10-21)
		* Update data, add "immune_bot" keyvalue

	* v2.4 (2026-9-6)
		* Add minigun damage modify
		* Update data, add "minigun" keyvalue

	* v2.3 (2026-2-26)
		* Update data, add two keyvalue
		* Immune FF damage when attacker crouches
		* Immune FF damage when victim crouches

	* v2.2 (2026-2-8)
		* If the damage exceeds the victim's health, set the damage to the same value as their health.

	* v2.1 (2025-9-2)
		* Updata data

	* v2.0 (2024-10-16)
		* Update cvars
		* Updata data

	* v1.9 (2024-9-21)
		* Add data config
		* Update cvars

	* v1.8 (2024-8-7)
		* Add Gamedata
		* Optimize code and improve performance
		* Update cvars
		
	* v1.7 (2023-11-18)
		* Add Chainsaw damage
		* Fixed fire bullet damage
		* Add grenade launcher damage

	* v1.6 (2023-5-4)
		* Fixed Melee damage

	* v1.5
		* Translation Support

	* v1.4
		* Initial Release
</details>

- - - -
# 中文說明
隊友開槍射你會反彈傷害，多功能版本

* 原理
	* 控制每個友傷的種類，免疫受傷或者反彈傷害，詳見文件: [data/anti-friendly_fire_V2.cfg](data/anti-friendly_fire_V2.cfg)
		* 內有中文說明，可點擊查看
	* 一秒後計算總友傷，然後反彈給攻擊者
		* 插件自帶傷害提示
	* 受害者或是攻擊者蹲下時不會造成與受到友傷，可到data文件調整這項功能
	* 🟥切勿與其他會修改友傷的插件並用

* <details><summary>指令中文介紹 (點我展開)</summary>

	* cfg/sourcemod/anti-friendly_fire_V2.cfg
		```php
		// [1=開啟插件, 0=關閉插件]
		anti-friendly_fire_V2_enable "1"

		// 如何顯示友傷提示. (0=關閉, 1:聊天視窗; 2: Hint視窗; 3: 畫面中心)
		anti-friendly_fire_V2_announce_type "1"

		// 此插件會讀取的文件設定名稱
		// 預設: data/anti-friendly_fire_V2.cfg
		anti-friendly_fire_V2_read_data "data/anti-friendly_fire_V2.cfg"
		```
</details>
