BaseURL: `http://<domain>/api/`

# Post
블로그 글

## Post List
블로그 글 목록을 리턴

- URL: `/posts/`
- Method: `GET`

### Response

Structure
```json
[
    {Post Object},
    {Post Object},
    {Post Object}
]
```

Example
```json
[
    {
        "pk": 1,
        "title": "Post1",
        "content": "class PostListCreateAPIView(generics.ListCreateAPIView):\r\n    queryset = Post.objects.all()\r\n    serializer_class = PostSerializer",
        "is_published": false,
        "created": "2019-07-12T07:13:11.419471Z",
        "modified": "2019-07-12T07:13:11.419502Z"
    },
    {
        "pk": 2,
        "title": "Post2",
        "content": "class CommentListCreateAPIView(generics.ListCreateAPIView):\r\n    queryset = Comment.objects.all()\r\n    serializer_class = CommentSerializer",
        "is_published": false,
        "created": "2019-07-12T07:13:17.759457Z",
        "modified": "2019-07-12T07:13:17.759513Z"
    },
    {
        "pk": 3,
        "title": "Post3",
        "content": "from django.contrib import admin\r\n\r\nfrom .models import Post\r\n\r\nadmin.site.register(Post)",
        "is_published": false,
        "created": "2019-07-12T07:13:24.773460Z",
        "modified": "2019-07-12T07:13:24.773488Z"
    },
    {
        "pk": 4,
        "title": "PostTitle",
        "content": "PostContent",
        "is_published": false,
        "created": "2019-07-12T08:09:15.315980Z",
        "modified": "2019-07-12T08:09:15.316028Z"
    }
]
```

## Post Create
블로그 글을 작성

- URL: `/posts/`
- Method: `POST`
- Authorization: required

### Request

- title (String)
- content (String)

### Response

Structure
```json
{Post Object}
```

Example
```json
{
    "pk": 4,
    "title": "PostTitle",
    "content": "PostContent",
    "is_published": false,
    "created": "2019-07-12T08:09:15.315980Z",
    "modified": "2019-07-12T08:09:15.316028Z"
}
```