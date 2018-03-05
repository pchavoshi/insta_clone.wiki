```
{
  entities: {
    photos: {
      1: {
        id: 1,
        user_id: (foreign key) 11,
        likes: 12,
        current_user_likes: false
      }
    },
    users: {
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        followed_users: (foreign key) [id, id, id, id],
        photo_ids: (foreign key) [id, id, id]
      }
    },
    comments: {
       12: {
        id: 12, 
        photo_id: (foreign key) 25, 
        comment_parent_id: (foreign key) 1, 
        user_id: (foreign key) 1
     },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    id: 57,
    username: "blue_hawk",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```