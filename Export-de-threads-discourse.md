`RAILS_ENV=production bundle exec ruby script/discourse export_topics 18`

```
{
  "topics":[
    {
      "id":18,
      "title":"Un nouveau post",
      "created_at":"2021-09-01T16:57:58.602Z",
      "views":2,
      "category_id":34,
      "closed":false,
      "archived":false,
      "archetype":"regular",
      "posts":[
        {
          "id":26,
          "user_id":1,
          "post_number":1,
          "raw":"je teste un nouveau post",
          "created_at":"2021-09-01T16:57:58.767Z",
          "reply_to_post_number":null,
          "hidden":false,
          "hidden_reason_id":null,
          "wiki":false
        }
      ]
    }
  ],
  "users":[
    {
      "id":1,
      "email":"bertrand.gorge@neayi.com",
      "username":"bertrand.gorge",
      "name":"Bertrand Gorge",
      "created_at":"2021-08-24T08:43:10.074Z",
      "trust_level":1,
      "active":true,
      "last_emailed_at":"2021-09-16T10:34:23.209Z"
    }
  ]
}
```