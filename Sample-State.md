```
{
  entities: {
    photos: {
      1: {
        id: 1,
        user_id: 11,
        likes: 12,
        current_user_likes: false, 
        comment_ids: [id, id, id], 
        image_url: "google.com" 
      }
    },
    users: {
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        followed_users: [id, id, id, id],
        photo_ids: [id, id, id], 
        following_users: [id, id, id],
        comment_ids: [id, id, id],
      }
    },
    comments: {
       12: {
        id: 12, 
        photo_id: 25, 
        comment_parent_id: 1, 
        user_id: 1
     },
  ui: {
    loading: true/false
  },
  errors: {
    session: {
        ["Incorrect username/password combination"]
    }
  },
  session: {
    id: 57,
  }
}
```