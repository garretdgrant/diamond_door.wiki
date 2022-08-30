```js
{
	"entities": {
		"users": {
			"1": {
				"id": 1,
                "email": "user@gmail.com",
                "firstName": "Garret",
                "lastName": "Grant"
			}
		},
		"saves": {
			"1": {
				"id": 1,
                "user_id": 3,
                "job_id": 2
			}
		},
		"reviews": {
			"3": {
				"id": 3,
				"userId": 10,
				"companyId": 2,
				"body": "Best place ever to work",
				"rating": 4
			}
		},
		"jobs": {
			"12": {
				"id": 12,
                "companyId": 3,
                "title": "Software Engineer",
                "details": "Opening for experienced Software Engineer in SF...",
                "salary": 150000
			}
		}
	},
	"ui": {
	        "loading": false,
            "modal": true,
            "reviewSorting": ["recent", "best"]
		},
	"errors": {
		"signup": ["Please enter a valid email"],
		"login": ["Incorrect email/password"],
		},
	"session": { "currentUserId": 12 }
}
```