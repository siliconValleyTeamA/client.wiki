## 에러처리
- 200
- 404
- 500 이상

# ⭐️Log In
## Request

### Endpoint

**`POST`** `/api/login`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `id`    | `string` | User Github ID       |

language는 브라우저단에 저장
따라서 수정도 필요없음. 브라우저에서 수정하면됨.

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether signed in or not |


# ⭐️Log Out
## Request

### Endpoint

**`POST`** `/api/logout`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether signed in or not |

# ⭐️Get Schedule Project List
## Request

### Endpoint

**`GET`** `/api/schedule`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `projectList` | `Project[]` | Get Schedule Project list  |

# ⭐️Get Soon Success List
## Request

### Endpoint

**`GET`** `/api/success`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `projectList` | `Project[]` | Get Soon Success Project list  |


# ⭐️Get Jjim List
## Request

### Endpoint

**`GET`** `/api/jjim`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `jjimList` | `Jjim[]` | Get Jjim list  |

# ⭐️Create a Jjim 
## Request

### Endpoint

**`POST`** `/api/jjim/`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `project_id`       | `int` |    project id    |

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `jjim_id` | `int` | created jjim id |

# ⭐️Remove a Jjim 
## Request

### Endpoint

**`DELETE`** `/api/jjim/`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `jjim_id`       | `int` |    jjim id    |

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether deleted or not |

# ⭐️Get a History Data
## Request

### Endpoint

**`GET`** `/api/user/history`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `historyList` | `History[]` | Get History list  |

# ⭐️Get a Point
## Request

### Endpoint

**`GET`** `/api/user/point`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `point` | `int` | Get point information  |

# ⭐️Charging a point
## Request

### Endpoint

**`POST`** `/api/user/point/charge`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `point`       | `int` |    amount of point    |


## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether charged or not |

# ⭐️Funding a Project
## Request

### Endpoint

**`POST`** `/api/user/funding`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `project_id`       | `int` |   project id    |
| `point`       | `int` |    amount of point    |


## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether posted or not |

# ⭐️Get a Project List in Cart
## Request

### Endpoint

**`GET`** `/api/cart`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `projectList` | `Cart[]` | Get a Project List in Cart  |

# ⭐️Create a Cart 
## Request

### Endpoint

**`POST`** `/api/user/cart/`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `project_id`       | `int` |    project id    |

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `cart_id` | `int` | created cart id |

# ⭐️Modify a cart
## Request

### Endpoint

**`PUT`** `/api/user/cart/`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `Project_id`       | `int` |    project id    |
| `point` | `int` | amount of money |

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether modified or not |

# ⭐️Remove a Cart 
## Request

### Endpoint

**`DELETE`** `/api/user/cart/`

### Body

| Property   | Type     | Description   |
| ---------- | -------- | ------------- |
| `project_id`       | `int` |    project id    |

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `success` | `boolean` | Whether deleted or not |



# ⭐️Get ProjectList 
## Request

### Endpoint

**`GET`** `/api/category/:categoryId/:filterType`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `projectList` | `Project[]` | Get Project list |

# ⭐️Get CategoryList 
## Request

### Endpoint

**`GET`** `/api/category`


## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `categoryList` | `Category[]` | Get Category list |
# ⭐️PopularPage
## Request

### Endpoint

**`GET`** `/api/popular`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `popularProjectList` | `PopularList[]` | Popular Projects List |


# ⭐️Project Detail Page
## Request

### Endpoint

**`GET`** `/api/project/:projectId`

## Response

| Property  | Type      | Description              |
| --------- | --------- | ------------------------ |
| `projectId` | `int` | Project’s Unique Id |
| `picture` | `string` | Project’s Picture |
| `detail` | `string` | Project’s Description |
