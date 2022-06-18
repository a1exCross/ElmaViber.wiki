### [Регстрация Webhook](https://developers.viber.com/docs/api/rest-bot-api/#setting-a-webhook)
```go
import "github.com/a1exCross/ElmaViber"

func main(){
       var vb = ElmaViber.Session(SessionParams{
		Token: "TOKEN",
		Funcs: FuncList{ //список callback функций для отслеживания событий
			NewMessage:       MessageFromUser,
			SeenMessage:      SeenMessage,
			DeliveredMessage: DeliveredMessage,
			Subscribed:       SubscribedUser,
			Unsibcribed:      UnsibcribedUser,
			Failed:           FailedMessage,
		},
		Sender: Sender{ // структура, описывающая отправителя (чат - бота)
			Name: "TestViber",
		},
		StartMessage: "Здравствуйте!", // приветственное сообщение для нового пользователя
       })

       go func() {
		_ := V.SetWebhook(SetWebhookParams{
			Webhook: "https://248e-89-254-227-86.ngrok.io/webhook", // адрес вебхука, на который будут отправляться запросы
			Events:  []Event{Delivered, Failed, Message, Seen, Subscribed, Unsubscribed, ConversationStarted}, // события, которые необходимо отслеживать
		})

	}()
}
```