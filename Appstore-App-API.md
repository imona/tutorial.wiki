## Services

**Service URL:** /apps/getAllNewestApprovedApps  
**Method:** GET  
**Description:** Returns approved apps

**Service URL:** /apps/getAppDetails  
**Method:** GET  
**Description:** Returns details of given app

**Service URL:** /rest/searchApp   
**Method:** GET  
**Description:** Searchs app with given parameters

getAllNewestApprovedApps 
GET  - /apps/getAllNewestApprovedApps
Parameters:
Response JSON Object:
•	id (string)
•	addDate (date)
•	descriptionEnglish (string)
•	descriptionTurkish (string)
•	shortDescriptionEnglish (string)
•	shortDescriptionTurkish (string)
•	nameEnglish (string)
•	nameTurkish (string)
•	shortName (string)
Request:
GET https://www.imona.com/store/apps/getAllNewestApprovedApps
Content-Type: application/json
Host: https://www.imona.com/store

Response:
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Date: Mon, 16 Mar 2015 07:49:43 GMT

{
id: "ceef5844-849b-4891-83a1-d3702e11091b",
addDate: 1425046172000,
appVersion: 13,
approved: true,
published: true,
descriptionEnglish: "Employee performance evaluations can be made with this application. Make work plans, create performance targets for your employees. Track your employee performance, improve job satisfaction",
descriptionTurkish: "Şirket çalışanlarının değerlendirilmesi, gözlemlenmesi, verimliliklerinin arttırılmasını sağlayan uygulama. İş planları oluşturma, performans hedefleri belirleme ve personelin iş verimliliğinin ölçülmesinin yanı sıra çalışanların yaptıkları işten ve elde ettikleri başarılardan memnuniyet duymalarını amaçlayan uygulama. Veri yükleme, raporlama ve gösterge paneli işlevleri vardır. Veri yükleme, raporlama ve gösterge paneli işlevleri vardır.",
descriptionArabic: "",
shortDescriptionEnglish: "Employee performance evaluations can be made with this application. Make work plans, create performance targets for your employees. Track your employee performance, improve job satisfaction",
shortDescriptionTurkish: "Çalışanlar için performans değerlendirmelerinin yapılabileceği, değerlendirme periyotlarının belirlenebileceği, çalışma planlarının ve performans hedeflerinin düzenlenebileceği bir uygulamadır.",
shortDescriptionArabic: "",
nameEnglish: "Appraisal",
nameTurkish: "Performans Değerlendirme",
nameArabic: null,
platformVersion: 235,
userCount: null,
version: 14,


department: {
	id: 9,
	name: "CRM",
	type: "department",
version: 2,
english: "CRM",
turkish: "CRM",
arabic: "إدارة علاقات الزبائن",
spanish: null,
french: null,
german: null,
englishDescription: "Manage customer relations using the apps that are fully integrated with social media.",
turkishDescription: "Müşterilerinizi daha efektif yönetin, sosyal medya ile tam entegre uygulamalar sayesinde potansiyel müşteri yakalayın, veya mevcut müşterilerinize daha yakından iletişime geçerek toplam müşteri değerini yükseltin",
arabicDescription: "إدارة العلاقات مع الزبائن باستخدام التطبيقات التي تتكامل تماما مع وسائل الاعلام الاجتماعية",
spanishDescription: null,
frenchDescription: null,
germanDescription: null,
carousel: null
},
organization: {
	version: 3,
	loginPage: null,	
	about: null,	
	website: null,
	emailInfo: {
	id: 7,
	address: "support@imona.com",
	username: "support@imona.com",
	password: "Support9602392",
	smtpHost: "smtp.yandex.ru",
	smtpPort: 587,
	authRequired: true,
	sslRequired: true,
	taskTemplateEmailSubjectEnglish: "Test Subject",
	taskTemplateEmailBodyEnglish: "Test Body",
	taskTemplateEmailSubjectTurkish: "Deneme ",
	taskTemplateEmailBodyTurkish: "Deneme"
	},
		subscription: {
		id: 299,
		hasImonaPlayer: false,
		imonaPlayerAutoRenew: true,
		package: {
			id: 4,
			name: "Developer",
			descEnglish: "Developer",
			descArabic: null,
			descLocal: "Developer",
			descTurkish: "Yazılımcı"
		},
		startDate: 1404379012000,
		endDate: 1436433412000,
		status: "ACTIVE",
		extraUserCount: 50,
		isExtraUserCountAutoRenew: true,
		remainingSmsCount: 0,
		smsPackageAutoRenew: true,
		frequency: "MONTHLY",
		autoRenew: true
		},
	id: 484,
	code: "dfb2f995fcb84efbaeefbaee7269be94",
	name: "Imona",
	orgUniqueName: "imona",
	externalSystemId: null,
	taxOffice: null,
	taxNumber: null,
	tcNo: null,
	passportNo: null,
	phone: null,
	type: null,
	image: null,
	addresses: [ ]
	},
sector: null,
shortName: "appraisal2",
releaseNotes: "",
appPrice: {
id: 716,
type: "APP",
imonaPackage: null,
appShortName: "appraisal2",
createDate: 1392897832000,
amount: 30,
trialDays: 30,
unitCount: 1
},
icon: null
},
{
id: "f7017fbf-caee-4c86-a608-7742b1e0f72b",
addDate: 1423768328000,
appVersion: 24,
approved: true,
published: true,
descriptionEnglish: "Building a web site is recently enforced by government for corporate business' as a reference of online business card. With this free application, building a web site is no more a hassle but a matter of few mouse clicks. Sole pre-request being images and information provided by you, this application handles all the other work in building the web page.",
descriptionTurkish: "İşletmeler için bir web sitesi sahibi olmanın yasal olarak zorunlu halde getirildiği şu günlerde internet üzerindeki bir kart vizit görevi görebilecek olan internet sitenizin yapımı için bu ücretsiz uygulamadan faydalanabilirsiniz. Resim ve bilgileri sizden temin etmek dışında sadece birkaç tuşa basarak hızlı ve seri biçimde internet siteniz kısa sürede kullanıma hazır hale gelecektir.",
descriptionArabic: "",
shortDescriptionEnglish: "You can build and publish your company's website. Simple app to launch your fully responsive web and mobile website in minutes",
shortDescriptionTurkish: "Firmanızın için kendi web sitenizi yapabilir, bu siteyi yayınlayabilirsiniz.",
shortDescriptionArabic: "",
nameEnglish: "BYO Website",
nameTurkish: "Kendi Websiteni Yap",
nameArabic: null,
platformVersion: 153,
userCount: null,
version: 22,
department: {
	id: 9,
	name: "CRM",
	type: "department",
	version: 2,
	english: "CRM",
	turkish: "CRM",
	arabic: "إدارة علاقات الزبائن",
	spanish: null,
	french: null,
	german: null,
	englishDescription: "Manage customer relations using the apps that are fully                                        i   integrated with social media.",
	turkishDescription: "Müşterilerinizi daha efektif yönetin, sosyal medya ile tam                    e   entegre uygulamalar sayesinde potansiyel müşteri yakalayın, veya mevcut      	müşterilerinize daha yakından iletişime geçerek toplam müşteri değerini y	yükseltin",
	arabicDescription: "إدارة العلاقات مع الزبائن باستخدام التطبيقات التي تت	كامل تماما مع وسائل الاعلام الاجتماعية",
	spanishDescription: null,
	frenchDescription: null,
	germanDescription: null,
	carousel: null
},
organization: {
	version: 3,
	loginPage: null,
	about: null,
	website: null,
	emailInfo: {
		id: 7,
		address: "support@imona.com",
		username: "support@imona.com",
		password: "Support9602392",
		smtpHost: "smtp.yandex.ru",
		smtpPort: 587,
		authRequired: true,
		sslRequired: true,
		taskTemplateEmailSubjectEnglish: "Test Subject",
		taskTemplateEmailBodyEnglish: "Test Body",
		taskTemplateEmailSubjectTurkish: "Deneme ",
		taskTemplateEmailBodyTurkish: "Deneme"
		},
	subscription: {
		id: 299,
		hasImonaPlayer: false,
		imonaPlayerAutoRenew: true,
			package: {
			id: 4,
			name: "Developer",
			descEnglish: "Developer",
			descArabic: null,
			descLocal: "Developer",
			descTurkish: "Yazılımcı"
		},
		startDate: 1404379012000,
		endDate: 1436433412000,
		status: "ACTIVE",
		extraUserCount: 50,
		isExtraUserCountAutoRenew: true,
		remainingSmsCount: 0,
		smsPackageAutoRenew: true,
		frequency: "MONTHLY",
		autoRenew: true
		},
	id: 484,
	code: "dfb2f995fcb84efbaeefbaee7269be94",
	name: "Imona",
	orgUniqueName: "imona",
	externalSystemId: null,
	taxOffice: null,
	taxNumber: null,
	tcNo: null,
	passportNo: null,
	phone: null,
	type: null,
	image: null,
	addresses: [ ]
	},
sector: {
	id: 20,
	name: "Miscellaneous",
	type: "sector",
	version: 1,
	english: "Miscellaneous",
	turkish: "Genel",
	arabic: null,
	spanish: null,
	french: null,
	german: null,
	englishDescription: "",
	turkishDescription: "",
	arabicDescription: null,
	spanishDescription: null,
	frenchDescription: null,
	germanDescription: null,
	carousel: null
	},
shortName: "byowebsite",
releaseNotes: "",
appPrice: {
	id: 722,
	type: "APP",
	imonaPackage: null,
	appShortName: "byowebsite",
	createDate: 1392897933000,
	amount: 20,
	trialDays: 30,
	unitCount: 1
},
icon: null
}
  








getAppDetails 
GET  - /apps/getAppDetails
Parameters:
Response JSON Object:
•	id (string)
•	addDate (date)
•	descriptionEnglish (string)
•	descriptionTurkish (string)
•	shortDescriptionEnglish (string)
•	shortDescriptionTurkish (string)
•	nameEnglish (string)
•	nameTurkish (string)
Request:
GET https://www.imona.com/store/apps/getAllNewestApprovedApps
Content-Type: application/json
Host: https://www.imona.com/store

Response:
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Date: Mon, 16 Mar 2015 07:49:43 GMT

references: [ ],
medias: [
	{
	id: 4237,
	icon: null,
	video: null,
	carousel: null
	},
],
appProvider: {
	id: 8,
	name: "ImonaCloud",
	about: "Imona firması, bulut bilişim alanında yenilikçi özellikleri ile küresel       ö   ölçekte değer yaratacak olan ImonaCloud bulut platformunu geliştiren, Tübitak,       K   Kosgeb ve Sanayi Bakanlığı Santez programı tarafından desteklenen bir ARGE f     i   firmasıdır.",
	address: "ITU Ayazaga Kampusu, Teknokent ARI-3, No: B204-2, 34469, Maslak    Istanbul",
	phone: "+90 212 366 57 46",
	website: "http://www.imonacloud.com/",
	logo: null, 
	appShortName: "byowebsite"
}




searchApp 
GET  - /rest/searchApp
Parameters:
•	appName (string)
•	dept (string)
•	sect (string)
Response JSON Object:
•	id (string)
•	addDate (date)
•	descriptionEnglish (string)
•	descriptionTurkish (string)
•	shortDescriptionEnglish (string)
•	shortDescriptionTurkish (string)
•	nameEnglish (string)
•	nameTurkish (string)
•	shortName (string)
Request:
GET https://www.imona.com/store/rest/searchApp?appName=byo&dept=crm&sect=misc
Content-Type: application/json
Host: https://www.imona.com/store

Response:
HTTP/1.1 200 OK
{
id: "f7017fbf-caee-4c86-a608-7742b1e0f72b",
addDate: 1423768328000,
appVersion: 24,
approved: true,
published: true,
descriptionEnglish: "Building a web site is recently enforced by government for corporate business' as a reference of online business card. With this free application, building a web site is no more a hassle but a matter of few mouse clicks. Sole pre-request being images and information provided by you, this application handles all the other work in building the web page.",
descriptionTurkish: "İşletmeler için bir web sitesi sahibi olmanın yasal olarak zorunlu halde getirildiği şu günlerde internet üzerindeki bir kart vizit görevi görebilecek olan internet sitenizin yapımı için bu ücretsiz uygulamadan faydalanabilirsiniz. Resim ve bilgileri sizden temin etmek dışında sadece birkaç tuşa basarak hızlı ve seri biçimde internet siteniz kısa sürede kullanıma hazır hale gelecektir.",
descriptionArabic: "",
shortDescriptionEnglish: "You can build and publish your company's website. Simple app to launch your fully responsive web and mobile website in minutes",
shortDescriptionTurkish: "Firmanızın için kendi web sitenizi yapabilir, bu siteyi yayınlayabilirsiniz.",
shortDescriptionArabic: "",
nameEnglish: "BYO Website",
nameTurkish: "Kendi Websiteni Yap",
nameArabic: null,
platformVersion: 153,
userCount: null,
version: 22,
department: {
	id: 9,
	name: "CRM",
	type: "department",
	version: 2,
	english: "CRM",
	turkish: "CRM",
	arabic: "إدارة علاقات الزبائن",
	spanish: null,
	french: null,
	german: null,
	englishDescription: "Manage customer relations using the apps that are fully                                        i   integrated with social media.",
	turkishDescription: "Müşterilerinizi daha efektif yönetin, sosyal medya ile tam                    e   entegre uygulamalar sayesinde potansiyel müşteri yakalayın, veya mevcut      	müşterilerinize daha yakından iletişime geçerek toplam müşteri değerini y	yükseltin",
	arabicDescription: "إدارة العلاقات مع الزبائن باستخدام التطبيقات التي تت	كامل تماما مع وسائل الاعلام الاجتماعية",
	spanishDescription: null,
	frenchDescription: null,
	germanDescription: null,
	carousel: null
},
organization: {
	version: 3,
	loginPage: null,
	about: null,
	website: null,
	emailInfo: {
		id: 7,
		address: "support@imona.com",
		username: "support@imona.com",
		password: "Support9602392",
		smtpHost: "smtp.yandex.ru",
		smtpPort: 587,
		authRequired: true,
		sslRequired: true,
		taskTemplateEmailSubjectEnglish: "Test Subject",
		taskTemplateEmailBodyEnglish: "Test Body",
		taskTemplateEmailSubjectTurkish: "Deneme ",
		taskTemplateEmailBodyTurkish: "Deneme"
		},
	subscription: {
		id: 299,
		hasImonaPlayer: false,
		imonaPlayerAutoRenew: true,
			package: {
			id: 4,
			name: "Developer",
			descEnglish: "Developer",
			descArabic: null,
			descLocal: "Developer",
			descTurkish: "Yazılımcı"
		},
		startDate: 1404379012000,
		endDate: 1436433412000,
		status: "ACTIVE",
		extraUserCount: 50,
		isExtraUserCountAutoRenew: true,
		remainingSmsCount: 0,
		smsPackageAutoRenew: true,
		frequency: "MONTHLY",
		autoRenew: true
		},
	id: 484,
	code: "dfb2f995fcb84efbaeefbaee7269be94",
	name: "Imona",
	orgUniqueName: "imona",
	externalSystemId: null,
	taxOffice: null,
	taxNumber: null,
	tcNo: null,
	passportNo: null,
	phone: null,
	type: null,
	image: null,
	addresses: [ ]
	},
sector: {
	id: 20,
	name: "Miscellaneous",
	type: "sector",
	version: 1,
	english: "Miscellaneous",
	turkish: "Genel",
	arabic: null,
	spanish: null,
	french: null,
	german: null,
	englishDescription: "",
	turkishDescription: "",
	arabicDescription: null,
	spanishDescription: null,
	frenchDescription: null,
	germanDescription: null,
	carousel: null
	},
shortName: "byowebsite",
releaseNotes: "",
appPrice: {
	id: 722,
	type: "APP",
	imonaPackage: null,
	appShortName: "byowebsite",
	createDate: 1392897933000,
	amount: 20,
	trialDays: 30,
	unitCount: 1
},
icon: null
}







