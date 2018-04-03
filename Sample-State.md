```JS
{
  entities: {
    articles: {
      1: {
      id: 1,
      title: "Macbook 2017 Tear Down Guide",
      body: "how to dissasemble a macbook",
      user_id: 2,
      favorites: 12,
      comment_ids: [4,5],
      step_ids: [1,2,3],
      image_id: [1,2,3],
      video_id: [1,2,3]
      },
    },

    users: {
      1: {
      id: 1,
      username: "Guest",
      email: "Guest@gmail.com",
      profile_img: "profile_img_url.png",

      },
    },

    comments: {
      3: {
      id: 3,
      body: "Amazing instructions!",
      user_id: 3,
      article_id: 1
      }
    },
  },

  ui:{
    loading: true/false
  },

  errors:{
    login_form: ["username or password is incorrect"],
    article_form: ["title and description cannot be blank "],
    step_form: ["title and description cannot be blank"],
    comment_form: ["comment cannot be blank"]
  },

  session:{
    current_user: {
      id: 1,
      username: "guest"
    }
  }
}


```