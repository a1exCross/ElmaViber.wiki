### [Получение информации о текущем аккаунте](https://developers.viber.com/docs/api/rest-bot-api/#get-account-info)
```go
import "github.com/a1exCross/ElmaViber"

func main(){
        var V = ElmaViber.Session(...)  
      
        r, _ := V.GetAccountInfo()
}
```

### [Получение информации о пользователе](https://developers.viber.com/docs/api/rest-bot-api/#get-user-details)
```go
import "github.com/a1exCross/ElmaViber"

func main(){
        var V = ElmaViber.Session(...)  
      
        res, _ := V.GetUserDetails(user_id)
}
```

### [Получение статусов пользователей](https://developers.viber.com/docs/api/rest-bot-api/#get-online)
```go
import "github.com/a1exCross/ElmaViber"

func main(){
        var V = ElmaViber.Session(...)  
      
        res, _ := V.GetOnline([]string{"user_id"})
}
```