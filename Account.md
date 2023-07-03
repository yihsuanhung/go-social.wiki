```mermaid
mindmap
root((會員系統))
	註冊
		信箱註冊
			發送確認信
		手機註冊
			發送確認簡訊
		第三方註冊
			google
			fb
			line
	登入
		信箱/帳號 + 密碼
		圖形驗證碼
		忘記密碼
			發送到信箱
		第三方登入
	    google
	    fb
	    line
	權限
		文章
			閱讀
		    所有人都可以閱讀
			新增、編輯、刪除
		    與登入者相同才可以
	設定
		綁定
	    第三方
	        google
	        fb
	        line
	    信箱
	        發送確認信
	    手機
	        發送確認簡訊
		刪除帳號
		帳號
	    檢查重複
		更改密碼
	    強度檢查
		個人資訊
	    Avatar
	    Name
	    Nick name
	    手機
	    信箱
		
```
<h1>Table</h1>
<h2>User</h2>


Field | Type | Key | Required | Unique | Misc
-- | -- | -- | -- | -- | --
id | id | PK | ✅ |   | user id
user name | string |   | ✅ |   |  
display name | string |   | ✅ |   |  
email | string |   | ✅ | ✅ |  
account status | number |   | ✅ |   | 0:啟用 1: 未啟用(Email也尚未驗證過) 2:停權 3: phone 驗證中 (已通過 email 驗證)
avatar | string |   | ✅ |   |  
birthday | date |   | ✅ |   |  
gender | number |   |   |   | 0:男 1:女 2:不想透露
phone number | string |   |   | ✅ |  
registration date | date |   |   |   |  
last login date | date |   |   |   |  


<h2>Account</h2>


Field | Type | Key | Required | Unique | Misc
-- | -- | -- | -- | -- | --
id | id | PK | ✅ |   |  
user id | id | FK | ✅ |   |  
token | string |   | ✅ | ✅ | required




<h1>註冊流程</h1>
<ol>
<li>填個人資料
<ol>
<li>使用者名稱（必填，與資料庫不可重複）</li>
<li>其他個資（選填，可以之後填寫，包含：顯示名稱、生日、性別等）</li>
</ol>
</li>
<li>選註冊方式
<ol>
<li>信箱 / 手機（流程相同，以下用信箱說明）
<ol>
<li>輸入信箱</li>
<li>檢查信箱是否重複，沒重複才可繼續</li>
<li>發送驗證信到信箱（10 分鐘過期、每分鐘只能發送 1 封）
<ol>
<li>驗證成功：資料庫建立 user，狀態設定為啟用（在此之前不會在db中建立資料）</li>
<li>驗證失敗：回上一步</li>
</ol>
</li>
</ol>
</li>
<li>第三方
<ol>
<li>選擇地方三驗證方式：google, fb, line
<ol>
<li>驗證成功：資料庫建立 user</li>
<li>驗證失敗：回上一步</li>
</ol>
</li>
</ol>
</li>
</ol>
</li>
<li>註冊完成，導入到登入畫面（or 自動登入）</li>
</ol>
<h1>功能</h1>
<p>不登入依舊能夠使用整個系統的大部分功能，以下會針對特定功能做限制</p>
<h2>Articles</h2>
<p>未登入：</p>
<ul>
<li>閱讀（未受保護的）文章</li>
</ul>
<p>以登入：</p>
<ul>
<li>留言</li>
<li>Like</li>
</ul>
<p>登入者同文章作者：</p>
<ul>
<li>新增/修改/刪除</li>
</ul>
