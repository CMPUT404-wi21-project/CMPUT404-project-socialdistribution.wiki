# Documentation

This project is based on React, and axios is used to cover the ajax usage.

There are, PUT, POST, DELETE, GET methods adapting into the dispatch.

### Authentication actions

```
// Check token & load user
export const loadUser = () => (dispatch, getState) => {
    // User Loading
    dispatch({ type: USER_LOADING });
    
        // Fetch the user
    axios.get(process.env.REACT_APP_HOST +
        '/api/author/current/', tokenConfig(getState))
        .then(res => dispatch({
            type: USER_LOADED,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status));
            dispatch({
                type: AUTH_ERROR,
            });
        });
}

// REGISTER
export const register = ({username, password, github, displayName}) => dispatch => {
    // Header
    const config = {
        headers: {
            'Content-Type': 'application/json',
        }
    } 

    // Request body
    const body = JSON.stringify({username, password, github, displayName});

    axios.post(process.env.REACT_APP_HOST +
        '/author/register/', body, config)
        .then(res => dispatch({
            type: REGISTER_SUCCESS,
        }))
        .catch(err => {
            dispatch(returnMultiErrors(Object.entries(err.response.data), err.response.status, "REGISTER_FAIL"));
            dispatch({type: REGISTER_FAIL});
        });
}

// LOGIN
export const login = ({username, password}) => dispatch => {
    // Header
    const config = {
        headers: {
            'Content-Type': 'application/json',
        }
    } 

    // Request body
    const body = JSON.stringify({username, password });
    axios.post(process.env.REACT_APP_HOST +
        '/author/login/', body, config)
        .then(res => dispatch({
            type: LOGIN_SUCCESS,
            payload: res.data,
            })
        )
        .catch(err => {
            dispatch(returnErrors(err.response.data.detail, err.response.status, "LOGIN_FAIL"));
            dispatch({type: LOGIN_FAIL});
        });
}
```

### Comment Actions
```
// Write a method to create a comment for a givn post
export const createComment = (post_url, {content, contentType}) => (dispatch, getState) => {
    dispatch({type: CREATE_COMMENT});
    let postURL = new URL(post_url);

    let url = `${post_url}/comments`;
    let headers = tokenConfig(getState);

    if (postURL.origin !== process.env.REACT_APP_HOST) {
        // We are trying to make a remote request, tunnel through the backend
        headers.headers['X-Url'] = url;
        headers.headers['X-Request-Host'] = postURL.origin;
        url = `${process.env.REACT_APP_HOST}${postURL.pathname}/comments`;
    }

    axios.post(url, {content, contentType}, headers)
        .then((res) => {
            dispatch({
                type: CREATE_COMMENT_SUCCESS,
                payload: res.data,
            })
        })
        .catch((err) => {
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, 'CREATE_COMMENT_FAIL'));
            dispatch({type: CREATE_COMMENT_FAIL});
        })
}

export const getComments = (post_url, page) => (dispatch, getState) => {
    // Make a post request to get the comments for the given post
    dispatch({type: GET_COMMENTS});
    let postURL = new URL(post_url);
    
    let url = `${post_url}/comments?page=${page}`;
    let headers = tokenConfig(getState);

    // Check if the request is for remote comments
    if (postURL.origin !== process.env.REACT_APP_HOST) {
        headers.headers['X-Url'] = url // Url of the remote request
        headers.headers['X-Request-Host'] = postURL.origin;
        url = `${process.env.REACT_APP_HOST}${postURL.pathname}/comments?page=${page}`;
    }

    axios.get(url, headers)
        .then(res => {
            dispatch({
                type: GET_COMMENTS_SUCCESS,
                payload: res.data.comments,
                nextPage: !!res.data.next,
            });
        })
        .catch(err => {
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, 'GET_COMMENTS_FAIL'));
            dispatch({type: GET_COMMENTS_FAIL});
        })
}
```

### Inbox Actions
```
// GET inbox by authorID
export const getCurAuthorInbox = (page, size) => (dispatch, getState) => {
    dispatch({ type: GET_INBOX})
    axios.get(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/inbox?page=${page}&size=${size}`, tokenConfig(getState))
        .then(res => dispatch({
            type: GET_INBOX_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "GET_INBOX_FAIL"));
            dispatch({
                type: GET_INBOX_FAIL,
            });
        });
}
// DELETE all inbox for current author
export const deleteinbox = () => (dispatch, getState) => {
    dispatch({ type: DELETE_INBOX })
    axios.delete(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/inbox`, tokenConfig(getState))
        .then(res => dispatch({
            type: DELETE_INBOX_SUCCESS,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "DELETE_INBOX_FAIL"));
            dispatch({
                type: DELETE_INBOX_FAIL,
            });
        });
}


// POST(add) friend by url
export const addFriendByURL = (author_id, friend_url) => (dispatch, getState) => {
    var url = process.env.REACT_APP_HOST + `/author/${author_id}/friends/`
    // State that we are posting to server
    dispatch({ type: ACCEPT_FRIEND_REQUEST })
    // Send request to post friend
    axios.post(url, {"url":friend_url}, profileRemoteHeader(getState, url))
        .then(res => dispatch({
            type: ACCEPT_FRIEND_REQUEST_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            if(err.response.data["detail"] != undefined){
                dispatch(returnErrors(err.response.data["detail"], err.response.status, "ACCEPT_FRIEND_REQUEST_FAIL"));
            }
            else{
                dispatch(returnErrors(err.response.data["non_field_errors"][0], err.response.status, "ACCEPT_FRIEND_REQUEST_FAIL"));
            }            
            dispatch({
                type: ACCEPT_FRIEND_REQUEST_FAIL,
            });
        });
}

// DELETE a single inbox for current author by item_id
export const deleteinboxByID= (item_id) => (dispatch, getState) => {
    dispatch({ type: DELETE_INBOX })
    axios.delete(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/inbox/${item_id}`, tokenConfig(getState))
        .then(res => dispatch({
            type: DELETE_INBOX_SUCCESS,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "DELETE_INBOX_FAIL"));
            dispatch({
                type: DELETE_INBOX_FAIL,
            });
        });
}
```

### Like Actions
```
export const createLikeComment = (object, callback) => (dispatch, getState) => {
    // Options can be anything, I will include index in comment list
    dispatch({type: CREATE_LIKE_COMMENT})
    let objectURL = new URL(object.author.id);
    let likeObjectUrl = new URL(object.id); // URL of original server from which the comment comes
    // Ensure we let the comment server deal with it
    let origin = likeObjectUrl.origin;
    let current_author_id = getState().auth.user.pk;
    let pathname = `/author/${current_author_id}`;
    let url = `${origin}${pathname}/likes`;

    // ===== TEST BLOCK (REMOVE) ===========
    if (origin === "http://172.28.0.5:8080") {
        url = `http://localhost:8080${pathname}/likes`;
        origin = "http://localhost:8080";
    }
    if (origin === "http://172.28.0.3:8000") {
        url = `http://localhost:8000${pathname}/likes`;
        origin = "http://localhost:8000";
    }
    // ===== TEST BLOCK (ABOVE) ============
    let headers = tokenConfig(getState);
    if (origin !== process.env.REACT_APP_HOST) {
        headers.headers['X-Url'] = url;
        headers.headers['X-Request-Host'] = origin;
        url = `${process.env.REACT_APP_HOST}${pathname}/likes`;
    }
    axios.post(url, object, headers)
        .then(res => {
            dispatch({
                type: CREATE_LIKE_COMMENT_SUCCESS,
            })
            callback(res);
        })
        .catch(err => {
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, 'CREATE_LIKE_COMMENT_FAIL'));
            dispatch({type: CREATE_LIKE_COMMENT_FAIL});
        })
}

export const createLike = (type, object) => (dispatch, getState) => {
    // Get the host from the object url id and then send to inbox
    dispatch({type: CREATE_LIKE})
    let objectURL = new URL(object.author.id);

    let url = `${object.author.id}/likes`;
    let headers = tokenConfig(getState);

    if (objectURL.origin !== process.env.REACT_APP_HOST) {
        headers.headers['X-Url'] = url;
        headers.headers['X-Request-Host'] = objectURL.origin;
        url = `${process.env.REACT_APP_HOST}${objectURL.pathname}/likes`;
    }
    axios.post(url, object, headers)
        .then(res => {
            dispatch({
                type: CREATE_LIKE_SUCCESS,
                payload: res.data,
            })
        })
        .catch(err => {
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, 'CREATE_LIKE_FAIL'));
            dispatch({type: CREATE_LIKE_FAIL});
        })
}

export const getLikes = (type, object) => (dispatch, getState) => {
    dispatch({type: GET_LIKES})
    let objectURL = new URL(object.id); 

    let url = `${object.id}/likes`;
    let headers = tokenConfig(getState);

    // Check if the request is for remote comments
    if (objectURL.origin !== process.env.REACT_APP_HOST) {
        headers.headers['X-Url'] = url;
        headers.headers['X-Request-Host'] = objectURL.origin;
        url = `${process.env.REACT_APP_HOST}${objectURL.pathname}/likes`;
    }
    axios.get(url, headers)
        .then(res => {
            let isLiked = false;
            for (let i = 0; i < res.data.length;i++) {
                if (res.data[i].author.id == getState().auth.user.fields.url) {
                    isLiked = true;
                    break;
                }
            }
            dispatch({
                type: GET_LIKES_SUCCESS,
                isLiked: isLiked,
                payload: res.data,
            })
        })
        .catch(err => {
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, 'GET_LIKES_FAIL'));
            dispatch({type: GET_LIKES_FAIL});
        })
}
```

### Post Actions
```
// CREATE POST
export const createPost = (post) => (dispatch, getState) => {
    // State that we are creating a post
    dispatch({type: CREATE_POST})
    // Send request to create the post
    axios.post(process.env.REACT_APP_HOST + 
        `/author/${getState().auth.user.pk}/posts/`, post, tokenConfig(getState))
        .then(res => {
            dispatch({
                type: CREATE_POST_SUCCESS,
                payload: res.data,
            });
        })
        .catch(err => {
            // Certain errors hold the data in the .data.detail so we are handling that here
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, "CREATE_POST_FAIL"));
            dispatch({type: CREATE_POST_FAIL});
        })
}

// CREATE POST By ID
export const createPostByID = (post, postID) => (dispatch, getState) => {
    // State that we are creating a post
    dispatch({type: CREATE_POST})
    // Send request to create the post
    axios.put(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/posts/${postID}`, post, tokenConfig(getState))
        .then(res => {
            dispatch({
                type: CREATE_POST_SUCCESS,
                payload: res.data,
            });
        })
        .catch(err => {
            // Certain errors hold the data in the .data.detail so we are handling that here
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, "CREATE_POST_FAIL"));
            dispatch({type: CREATE_POST_FAIL});
        })
}

export const editPost = (post,id) => (dispatch, getState) => {
    // State that we are creating a post
    dispatch({type: EDIT_POST})
    // Send request to edit the post
    axios.post(process.env.REACT_APP_HOST + 
        `/author/${getState().auth.user.pk}/posts/${id}`, post, tokenConfig(getState))
        .then(res => {
            dispatch({
                type: EDIT_POST_SUCCESS,
                // payload: res.data,
            });
        })
        .catch(err => {
            // Certain errors hold the data in the .data.detail so we are handling that here
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, "EDIT_POST_FAIL"));
            dispatch({type: EDIT_POST_FAIL});
        })
}

// GET POSTS by postID
export const getPostByPostId = (postID, postUrl) => (dispatch, getState) => {
    dispatch({ type: GET_POST })
    // add header to request
    let postURL = new URL(postUrl);
    let headers = tokenConfig(getState);

    // Check if the request is for remote comments
    if (postURL.origin.toString() !== process.env.REACT_APP_HOST.toString()) {
        headers.headers['X-Url'] = postUrl // Url of the remote request
        headers.headers['X-Request-Host'] = postURL.origin;
    }

    axios.get(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/posts/${postID}`, headers)
        .then(res => {
            dispatch({
                type: GET_POST_SUCCESS,
                payload: res.data,
            })
        })
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "GET_POST_FAIL"));
            dispatch({
                type: GET_POST_FAIL,
            });
        })
}

// GET POSTS by authorID
export const getCurAuthorPosts = (pageNum, size) => (dispatch, getState) => {
    dispatch({ type: GET_AUTHOR_POSTS })
    axios.get(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/posts/?page=${pageNum}&size=${size}`, tokenConfig(getState))
        .then(res => dispatch({
            type: GET_AUTHOR_POST_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "GET_AUTHOR_POST_FAIL"));
            dispatch({
                type: GET_AUTHOR_POST_FAIL,
            });
        });
}

// GET STREAM POSTS by authorID
export const getAuthorStreamPosts = (pageNum, size) => (dispatch, getState) => {
    dispatch({ type: GET_AUTHOR_POSTS })
    axios.get(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/stream/?page=${pageNum}&size=${size}`, tokenConfig(getState))
        .then(res => dispatch({
            type: GET_AUTHOR_POST_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "GET_AUTHOR_POST_FAIL"));
            dispatch({
                type: GET_AUTHOR_POST_FAIL,
            });
        });
}

// DELETE POSTS by authorID and PostID
export const deletePost = (id) => (dispatch, getState) => {
    dispatch({ type: DELETE_POST })
    axios.delete(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/posts/${id}`, tokenConfig(getState))
        .then(res => dispatch({
            type: DELETE_POST_SUCCESS,
            // payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "DELETE_POST_FAIL"));
            dispatch({
                type: DELETE_POST_FAIL,
            });
        });
}

```

### Profile actions
```
// GET profile by my authorID
export const getMyProfile = () => (dispatch, getState) => {
    // State that we are getting from server
    dispatch({ type: PROFILE_LOADING })
    
    // Send request to get the profile
    axios.get(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/`, profileLocalHeader(getState))
        .then(res => dispatch({
            type: PROFILE_LOAD_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "PROFILE_LOAD_FAIL"));
            dispatch({
                type: PROFILE_LOAD_FAIL,
            });
        });
}

// Update author profile on server
export const saveMyProfile = (profile) => (dispatch, getState) => {
    // State that we are saving to server
    dispatch({type: PROFILE_SAVING})
    // Send request to save the profile
    axios.post(process.env.REACT_APP_HOST + 
        `/author/${getState().auth.user.pk}/`, profile, profileLocalHeader(getState))
        .then(res => {
            dispatch({
                type: PROFILE_SAVE_SUCCESS,
                payload: res.data,
            });
        })
        .catch(err => {
            // Certain errors hold the data in the .data.detail so we are handling that here
            if (err.response.data.detail) {
                err.response.data = err.response.data.detail;
            }
            dispatch(returnErrors(err.response.data, err.response.status, "PROFILE_SAVE_FAIL"));
            dispatch({type: PROFILE_SAVE_FAIL});
        })
}


// GET my friends
export const getMyFriends = () => (dispatch, getState) => {
    // State that we are getting from server
    dispatch({ type: GET_MY_FRIENDS })
    // Send request to get the profile
    axios.get(process.env.REACT_APP_HOST +
        `/author/${getState().auth.user.pk}/friends/`, profileLocalHeader(getState))
        .then(res => dispatch({
            type: GET_MY_FRIENDS_SUCCESS,
            payload: res.data['items'],
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "GET_MY_FRIENDS_FAIL"));
            dispatch({
                type: GET_MY_FRIENDS_FAIL,
            });
        });
}

// GET my as friend
export const getMyAsFriend = () => (dispatch, getState) => {
    const config = profileRemoteHeader(getState, '')
    config['params'] = {url: getState().auth.user.fields.url} 
    // State that we are getting from server
    dispatch({ type: GET_MY_AS_FRIENDS })
    // Send request to get the profile
    axios.get(process.env.REACT_APP_HOST +
        `/author/asFriend/`, config)
        .then(res => dispatch({
            type: GET_MY_AS_FRIENDS_SUCCESS,
            payload: res.data['items'],
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "GET_MY_AS_FRIENDS_FAIL"));
            dispatch({
                type: GET_MY_AS_FRIENDS_FAIL,
            });
        });
}

// GET profile by url
export const getFriendProfileByURL = (url) => (dispatch, getState) => {
    var url_list = url.split('/')
    var len = url_list.length
    if (url_list[len-1].length == 0){
        var id = url_list[len-2]
    }
    else{
        var id = url_list[len-1]
    }
    // State that we are getting from server
    dispatch({ type: GET_SELECTED_FRIEND })
    // Send request to get the profile
    axios.get(process.env.REACT_APP_HOST +
        `/author/${id}/`, profileRemoteHeader(getState, url))
        .then(res => dispatch({
            type: GET_SELECTED_FRIEND_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data["detail"], err.response.status, "GET_SELECTED_FRIEND_FAIL"));
            dispatch({
                type: GET_SELECTED_FRIEND_FAIL,
            });
        });
}

// DELETE friend by url
export const deleteFriendByURL = (author_url, friend_url) => (dispatch, getState) => {
    // get id
    var url_list = author_url.split('/')
    var len = url_list.length
    if (url_list[len-1].length == 0){
        // has slash at the end
        var id = url_list[len-2]
        var x_url = author_url + 'friends/'
    }
    else{
        var id = url_list[len-1]
        var x_url = author_url + '/friends/'
    }
    // add friend url to body
    const config = profileRemoteHeader(getState, x_url)
    config['data'] = {url:friend_url}
    // State that we are getting from server
    dispatch({ type: DELETE_SELECTED_FRIEND })
    // Send request to get the profile
    axios.delete(process.env.REACT_APP_HOST +
        `/author/${id}/friends/`, config)
        .then(res => dispatch({
            type: DELETE_SELECTED_FRIEND_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data["detail"], err.response.status, "DELETE_SELECTED_FRIEND_FAIL"));
            dispatch({
                type: DELETE_SELECTED_FRIEND_FAIL,
            });
        });
}

// send friend request
export const sendFriendRequest = (friend_actor, author_object) => (dispatch, getState) => {
    // get id
    var url_list = author_object['url'].split('/')
    var len = url_list.length
    var url_list_2 = friend_actor['url'].split('/')
    var len_2 = url_list_2.length
    // id of friend_actor
    if (url_list_2[len_2-1].length == 0){
        // has slash at the end
        var id_2 = url_list_2[len_2-2]
    }
    else{
        var id_2 = url_list_2[len_2-1]
    }
    // id, url of author_object
    if (url_list[len-1].length == 0){
        // has slash at the end
        var id = url_list[len-2]
        var x_url = author_object['url'] + 'inbox'
        var x_url_2 = author_object['url'] + 'followers/' + id_2
    }
    else{
        var id = url_list[len-1]
        var x_url = author_object['url'] + '/inbox'
        var x_url_2 = author_object['url'] + '/followers/' + id_2
    }
    // add friend url to body
    const config = profileRemoteHeader(getState, x_url)
    // body
    const payload = {}
    payload['type'] = "Follow"
    payload['summary'] = friend_actor['displayName'] + ' wants to follow ' + author_object['displayName']
    payload['actor'] = friend_actor
    payload['object'] = author_object
    // State that we are getting from server
    dispatch({ type: SEND_FRIEND_REQUEST })
    // Send request to inbox
    axios.post(process.env.REACT_APP_HOST +
        `/author/${id}/inbox`, payload, config)
        .then(res => dispatch({
            type: SEND_FRIEND_REQUEST_SUCCESS,
            payload: res.data,
        }))
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "SEND_FRIEND_REQUEST_FAIL"));
            dispatch({
                type: SEND_FRIEND_REQUEST_FAIL,
            });
        });
 
    // put to follow
    axios.put(process.env.REACT_APP_HOST +
        `/author/${id}/followers/${id_2}`,{}, profileRemoteHeader(getState, x_url_2))
        .then(function (response) {
            // console.log(response);
          })
        .catch(err => {
            dispatch(returnErrors(err.response.data, err.response.status, "PUT follower fail"));            
        });
}
```
