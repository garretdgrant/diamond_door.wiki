```js
{
    "users": {
        "1": {
            "id": 1,
            "email": "user@gmail.com",
            "firstName": "Garret",
            "lastName": "Grant"
        }
    },
    "Follows": {
        "1": {
            "id": 1,
            "user_id": 3,
            "company_id": 2
        }
    },
    "reviews": {
        "3": {
            "id": 3,
            "userId": 10,
            "companyId": 2,
            "body": "Best place ever to work",
            "currentEmployee": false,
            "formerEmployee": true,
            "employmentStatus": "full-time",
            "jobTitle": "Software Engineer",
            "headLine": "Great Company to work for",
            "pros" : "pros of the company",
            "cons": "cons of the company",
            "advice": "advice to management",
            "rating": 4
        }
    },
    "Interviews": {
        "12": {
            "id": 12,
            "companyId": 3,
            "userId": 1,
            "title": "Software Engineer Interview",
            "process": "Applied online, interviewsed in person",
            "experience": "positive",
            "difficulty": "average",
            "offer": "declined",
            "questions": "why do you want to work for...?",
            "answer": "I love the company culture at..."
        }
    },

"errors": {
    "signup": ["Please enter a valid email"],
    "login": ["Incorrect email/password"]
    },
"session": { "currentUserId": 12 }
}
```