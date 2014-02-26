Chart Rest API can be used to retrieve charts on dashborad that are configured for an app.

## Authentication method  
Basic authentication is used. Provide your username & password in each request.  

## Services  
### Chart Query Service
**Service URL:** /rest/chart/{appShortName}
**Method:** GET  
**Description:** Retrieves all charts for an app. Chart metadata is sent along with the data that is required to render the chart. An example response which contains data for a pie chart and a column chart is shown below:

    [
        {
            "categories": [
                "Bekliyor",
                "Onaylandı",
                "Müşteri Kabul",
                "Revize",
                "Rededildi"
            ],
            "values": [
                1,
                0,
                1,
                0,
                0
            ],
            "dashboardItem": {
                "id": "53a1f92b-a6cb-4a90-80c4-a92ea02050ce",
                "xAxis": {
                    "id": "572343b4-e5f0-4aac-a4c3-9bae24a92fef",
                    "label": "X's",
                    "labelLanguage2": "X's",
                    "labelLanguage3": null,
                    "labelLanguage4": null,
                    "labelLanguage5": null,
                    "freq": null,
                    "xType": "_status",
                    "intervalSize": 0,
                    "intervalTerm": null,
                    "allXLabels": [
                        "X's",
                        "X's",
                        null,
                        null,
                        null
                    ]
                },
                "yAxis": {
                    "id": "4a465700-4331-4d92-9005-839525328eba",
                    "label": "Y's",
                    "labelLanguage2": "Y's",
                    "labelLanguage3": null,
                    "labelLanguage4": null,
                    "labelLanguage5": null,
                    "yFunction": "COUNT",
                    "yTerm": null,
                    "allYLabels": [
                        "Y's",
                        "Y's",
                        null,
                        null,
                        null
                    ]
                },
                "chartType": "PIE"
            }
        },
        {
            "categories": [
                "Closed Not Converted",
                "Open Not Converted",
                "Closed Converted",
                "Working Connected"
            ],
            "values": [
                0,
                0,
                0,
                0
            ],
            "dashboardItem": {
                "id": "b03fe7f6-dbb7-4790-ba61-a6e7a4dfe9ee",
                "xAxis": {
                    "id": "dac381e6-f231-4003-85d1-ad22544e47f4",
                    "label": "X's",
                    "labelLanguage2": "X's",
                    "labelLanguage3": null,
                    "labelLanguage4": null,
                    "labelLanguage5": null,
                    "freq": null,
                    "xType": "t_crm$leadstatuslist",
                    "intervalSize": 0,
                    "intervalTerm": null,
                    "allXLabels": [
                        "X's",
                        "X's",
                        null,
                        null,
                        null
                    ]
                },
                "yAxis": {
                    "id": "35827f40-92c5-425b-80dc-6b7dcf11facb",
                    "label": "Y's",
                    "labelLanguage2": "Y's",
                    "labelLanguage3": null,
                    "labelLanguage4": null,
                    "labelLanguage5": null,
                    "yFunction": "COUNT",
                    "yTerm": null,
                    "allYLabels": [
                        "Y's",
                        "Y's",
                        null,
                        null,
                        null
                    ]
                },
                "chartType": "COLUMN"
            }
        }
    ]