# VK.NET - Вконтакте API для .NET (C#)

Установка через Nuget
Package Manager

PM> Install-Package VkNet
.NET CLI

> dotnet add package VkNet
Описание методов API
Ниже приводятся все реализованные методы для работы с данными ВКонтакте.

## Авторизация
- [Authorize](https://vknet.github.io/vk/authorize/) - авторизация на сервере вконтакте и получение AccessToken.

## Пользователи
- [Users.Get](https://vknet.github.io/vk/users/get/) - Возвращает расширенную информацию о пользователях.
- [Users.GetFollowers](https://vknet.github.io/vk/users/getFollowers/) - Возвращает список идентификаторов пользователей, которые являются подписчиками пользователя.
- [Users.GetSubscriptions](https://vknet.github.io/vk/users/getSubscriptions/) - Возвращает список идентификаторов пользователей и сообществ, которые входят в список подписок пользователя.
- (Устаревший) [Users.GetNearby](https://vknet.github.io/vk/users/getNearby/) - Индексирует текущее местоположение пользователя и возвращает список пользователей, которые находятся вблизи.
- (Устаревший) [Users.IsAppUser](https://vknet.github.io/vk/users/isAppUser/) - Возвращает информацию о том, установил ли пользователь приложение.
- [Users.Report](https://vknet.github.io/vk/users/report/) - Позволяет пожаловаться на пользователя.
- [Users.Search](https://vknet.github.io/vk/users/search/) - Возвращает список пользователей в соответствии с заданным критерием поиска.

## Друзья
- [Friends.Add](https://vknet.github.io/vk/friends/add/) - Одобряет или создает заявку на добавление в друзья.
- [Friends.AddList](https://vknet.github.io/vk/friends/addList/) - Создает новый список друзей у текущего пользователя.
- [Friends.AreFriends](https://vknet.github.io/vk/friends/areFriends/) - Возвращает информацию о том, добавлен ли текущий пользователь в друзья у указанных пользователей.
- [Friends.Delete](https://vknet.github.io/vk/friends/delete/) - Удаляет пользователя из списка друзей или отклоняет заявку в друзья.
- [Friends.DeleteAllRequests](https://vknet.github.io/vk/friends/deleteAllRequests/) - Отмечает все входящие заявки на добавление в друзья как просмотренные.
- [Friends.DeleteList](https://vknet.github.io/vk/friends/deleteList/) - Удаляет существующий список друзей текущего пользователя.
- [Friends.Edit](https://vknet.github.io/vk/friends/edit/) - Редактирует списки друзей для выбранного друга.
- [Friends.EditList](https://vknet.github.io/vk/friends/editList/) - Редактирует существующий список друзей текущего пользователя.
- [Friends.Get](https://vknet.github.io/vk/friends/get/) - Возвращает список идентификаторов друзей пользователя или расширенную информацию о друзьях пользователя (при использовании параметра fields).
- (Устаревший) [Friends.GetAvailableForCall](https://vknet.github.io/vk/friends/getAvailableForCall/) - Позволяет получить список идентификаторов пользователей, доступных для вызова в приложении, используя метод JSAPI callUser. Подробнее о схеме вызова из приложений.
- [Friends.GetAppUsers](https://vknet.github.io/vk/friends/getAppUsers/) - Возвращает список идентификаторов друзей текущего пользователя, которые установили данное приложение.
- [Friends.GetByPhones](https://vknet.github.io/vk/friends/getByPhones/) - Возвращает список друзей пользователя, у которых завалидированные или указанные в профиле телефонные номера входят в заданный список.
- [Friends.GetLists](https://vknet.github.io/vk/friends/getLists/) - Возвращает список меток друзей текущего пользователя.
- [Friends.GetMutual](https://vknet.github.io/vk/friends/getMutual/) - Возвращает список идентификаторов общих друзей между парой пользователей.
- [Friends.GetOnline](https://vknet.github.io/vk/friends/getOnline/) - Возвращает список идентификаторов друзей пользователя, находящихся на сайте.
- [Friends.GetRecent](https://vknet.github.io/vk/friends/getRecent/) - Возвращает список идентификаторов недавно добавленных друзей текущего пользователя
- [Friends.GetRequests](https://vknet.github.io/vk/friends/getRequests/) - Возвращает информацию о полученных или отправленных заявках на добавление в друзья для текущего пользователя.
- [Friends.GetSuggestions](https://vknet.github.io/vk/friends/getSuggestions/) - Возвращает список профилей пользователей, которые могут быть друзьями текущего пользователя.
- [Friends.Search](https://vknet.github.io/vk/friends/search/) - Позволяет искать по списку друзей пользователей.


## Группы
- [Groups.addAddress](https://vknet.github.io/vk/groups/addAddresses/) - Позволяет добавить адрес в сообщество.
- [Groups.AddCallbackServer](https://vknet.github.io/vk/groups/addCallbackServer/) - !!Добавляет сервер для Callback API в сообщество.
- [Groups.AddLink](https://vknet.github.io/vk/groups/addLink/) - Позволяет добавлять ссылки в сообщество.
- [Groups.ApproveRequest](https://vknet.github.io/vk/groups/approveRequest/) - Позволяет одобрить заявку в группу от пользователя.
- [Groups.Ban](https://vknet.github.io/vk/groups/banUser/) - Добавляет пользователя в черный список сообщества.
- [Groups.Create](https://vknet.github.io/vk/groups/create/) - Создает новое сообщество.
- [Groups.DeleteAddress](https://vknet.github.io/vk/groups/deleteAddresses/) - Позволяет удалить адрес в сообществе.
- [Groups.DeleteCallbackServer](https://vknet.github.io/vk/groups/deleteCallbackServer/) - !!Удаляет сервер для Callback API из сообщества.
- [Groups.DeleteLink](https://vknet.github.io/vk/groups/deleteLink/) - Позволяет удалить ссылки из сообщества.
- [Groups.DisableOnline](https://vknet.github.io/vk/groups/disableOnline/) - !!Выключает статус «онлайн» в сообществе.
- [Groups.Edit](https://vknet.github.io/vk/groups/edit/) - Редактирует сообщество.
- [Groups.EditAddress](https://vknet.github.io/vk/groups/editAddresses/) - Позволяет отредактировать адрес в сообществе.
- [Groups.EditCallbackServer](https://vknet.github.io/vk/groups/editCallbackServer/) - !!Редактирует данные сервера для Callback API в сообществе.
- [Groups.EditLink](https://vknet.github.io/vk/groups/editLink/) - Позволяет редактировать ссылки в сообществе.
- [Groups.EditManager](https://vknet.github.io/vk/groups/editManager/) - Позволяет назначить/разжаловать руководителя в сообществе или изменить уровень его полномочий.
- [Groups.EnableOnline](https://vknet.github.io/vk/groups/enableOnline/) - !!Включает статус «онлайн» в сообществе.
- (Устаревший) [Groups.EditPlace](https://vknet.github.io/vk/groups/editPlace/) - Позволяет редактировать информацию о месте группы.
- [Groups.Get](https://vknet.github.io/vk/groups/get/) - Возвращает список сообществ указанного пользователя.
- [Groups.GetAddress](https://vknet.github.io/vk/groups/GetAddresses/) - Позволяет отредактировать адрес в сообществе.
- [Groups.GetBanned](https://vknet.github.io/vk/groups/getBanned/) - Возвращает список забаненных пользователей в сообществе.
- [Groups.GetById](https://vknet.github.io/vk/groups/getById/) - Возвращает информацию о заданном сообществе или о нескольких сообществах.
- [Groups.GetCallbackConfirmationCode](https://vknet.github.io/vk/groups/getCallbackConfirmationCode/) - Позволяет получить строку, необходимую для подтверждения адреса сервера в Callback API.
- [Groups.GetCallbackServers](https://vknet.github.io/vk/groups/getCallbackServers/) - !!Получает информацию о серверах для Callback API в сообществе.
- [Groups.GetCallbackSettings](https://vknet.github.io/vk/groups/getCallbackSettings/) - !!Позволяет получить настройки уведомлений Callback API для сообщества.
- [Groups.GetCatalog](https://vknet.github.io/vk/groups/getCatalog/) - Возвращает список сообществ выбранной категории каталога.
- [Groups.GetCatalogInfo](https://vknet.github.io/vk/groups/getCatalogInfo/) - Возвращает список категорий для каталога сообществ.
- [Groups.GetInvitedUsers](https://vknet.github.io/vk/groups/getInvitedUsers/) - Возвращает список пользователей, которые были приглашены в группу.
- [Groups.GetInvites](https://vknet.github.io/vk/groups/getInvites/) - Данный метод возвращает список приглашений в сообщества и встречи текущего пользователя.
- [Groups.GetLongPollServer](https://vknet.github.io/vk/groups/getLongPollServer/) - Возвращает данные для подключения к Bots Longpoll API.
- [Groups.GetLongPollSettings](https://vknet.github.io/vk/groups/getLongPollSettings/) - !!Получает настройки Bots Longpoll API для сообщества.
- [Groups.GetMembers](https://vknet.github.io/vk/groups/getMembers/) - Возвращает список участников сообщества.
- [Groups.GetOnlineStatus](https://vknet.github.io/vk/groups/getOnlineStatus/) - !!Получает информацию о статусе «онлайн» в сообществе.
- [Groups.GetRequests](https://vknet.github.io/vk/groups/getRequests/) - Возвращает список заявок на вступление в сообщество.
- [Groups.GetSettings](https://vknet.github.io/vk/groups/getSettings/) - Позволяет получать данные, необходимые для отображения страницы редактирования данных сообщества.
- [Groups.GetTokenPermissions](https://vknet.github.io/vk/groups/getTokenPermissions/) - !!Возвращает настройки прав для ключа доступа сообщества.
- [Groups.Invite](https://vknet.github.io/vk/groups/invite/) - Позволяет приглашать друзей в группу.
- [Groups.IsMember](https://vknet.github.io/vk/groups/isMember/) - Возвращает информацию о том, является ли пользователь участником сообщества.
- [Groups.Join](https://vknet.github.io/vk/groups/join/) - Данный метод позволяет вступить в группу, публичную страницу, а также подтвердить участие во встрече.
- [Groups.Leave](https://vknet.github.io/vk/groups/leave/) - Позволяет покинуть сообщество.
- [Groups.RemoveUser](https://vknet.github.io/vk/groups/removeUser/) - Позволяет исключить пользователя из группы или отклонить заявку на вступление.
- [Groups.ReorderLink](https://vknet.github.io/vk/groups/reorderLink/) - Позволяет менять местоположение ссылки в списке.
- [Groups.Search](https://vknet.github.io/vk/groups/search/) - Осуществляет поиск сообществ по заданной подстроке.
- [Groups.SetCallbackSettings](https://vknet.github.io/vk/groups/setCallbackSettings/) - !!Позволяет задать настройки уведомлений о событиях в Callback API.
- [Groups.SetLongPollSettings](https://vknet.github.io/vk/groups/setLongPollSettings/) - !!Задаёт настройки для Bots Long Poll API в сообществе.
- [Groups.Unban](https://vknet.github.io/vk/groups/unbanUser/) - Убирает пользователя из черного списка сообщества.
- Аудиозаписи [Решение по обходу блокировки API Audio](https://github.com/atckun/VkNet.AudioBypass)


## Установка через Nuget

Package Manager

PM> Install-Package VkNet.AudioBypassService
.NET CLI

> dotnet add package VkNet.AudioBypassService


- [Audio.Get](https://vknet.github.io/vk/audio/get/) - Возвращает список аудиозаписей пользователя или сообщества.
- [Audio.GetById](https://vknet.github.io/vk/audio/getById/) - Возвращает информацию об аудиозаписях.
[Audio.GetLyrics](https://vknet.github.io/vk/audio/getLyrics/) - Возвращает текст аудиозаписи.
[Audio.Search](https://vknet.github.io/vk/audio/search/) - Возвращает список аудиозаписей в соответствии с заданным критерием поиска.
[Audio.GetUploadServer](https://vknet.github.io/vk/audio/getUploadServer/) - Возвращает адрес сервера для загрузки аудиозаписей.
[Audio.Save](https://vknet.github.io/vk/audio/save/) - Сохраняет аудиозаписи после успешной загрузки.
[Audio.Add](https://vknet.github.io/vk/audio/add/) - Копирует аудиозапись на страницу пользователя или группы.
[Audio.Delete](https://vknet.github.io/vk/audio/delete/) - Удаляет аудиозапись со страницы пользователя или сообщества.
[Audio.Edit](https://vknet.github.io/vk/audio/edit/) - Редактирует данные аудиозаписи на странице пользователя или сообщества.
[Audio.Reorder](https://vknet.github.io/vk/audio/reorder/) - Изменяет порядок аудиозаписи, перенося ее между аудиозаписями, идентификаторы которых переданы параметрами after и before.
[Audio.Restore](https://vknet.github.io/vk/audio/restore/) - Восстанавливает аудиозапись после удаления.
[Audio.GetAlbums](https://vknet.github.io/vk/audio/getAlbums/) - Возвращает список альбомов аудиозаписей пользователя или группы.
[Audio.AddAlbum](https://vknet.github.io/vk/audio/addAlbum/) - Создает пустой альбом аудиозаписей.
[Audio.EditAlbum](https://vknet.github.io/vk/audio/editAlbum/) - Редактирует название альбома аудиозаписей.
[Audio.DeleteAlbum](https://vknet.github.io/vk/audio/deleteAlbum/) - Удаляет альбом аудиозаписей.
[Audio.MoveToAlbum](https://vknet.github.io/vk/audio/moveToAlbum/) - Перемещает аудиозаписи в альбом.
[Audio.SetBroadcast](https://vknet.github.io/vk/audio/setBroadcast/) - Транслирует аудиозапись в статус пользователю или сообществу.
[Audio.GetBroadcastList](https://vknet.github.io/vk/audio/getBroadcastList/) - Возвращает список друзей и сообществ пользователя, которые транслируют музыку в статус.
[Audio.GetRecommendations](https://vknet.github.io/vk/audio/getRecommendations/) - Возвращает список рекомендуемых аудиозаписей на основе списка воспроизведения заданного пользователя или на основе одной выбранной аудиозаписи.
[Audio.GetPopular](https://vknet.github.io/vk/audio/getPopular/) - Возвращает список аудиозаписей из раздела “Популярное”.
[Audio.GetCount](https://vknet.github.io/vk/audio/getCount/) - Возвращает количество аудиозаписей пользователя или сообщества.
Сообщения
[Messages.AddChatUser](https://vknet.github.io/vk/messages/addChatUser/) - Добавляет в мультидиалог нового пользователя.
[Messages.AllowMessagesFromGroup](https://vknet.github.io/vk/messages/allowMessagesFromGroup/) - !!Позволяет разрешить отправку сообщений от сообщества текущему пользователю.
[Messages.CreateChat](https://vknet.github.io/vk/messages/createChat/) - Создаёт беседу с несколькими участниками.
[Messages.Delete](https://vknet.github.io/vk/messages/delete/) - Удаляет сообщение.
[Messages.DeleteChatPhoto](https://vknet.github.io/vk/messages/deleteChatPhoto/) - Позволяет удалить фотографию мультидиалога.
[Messages.DeleteConversation](https://vknet.github.io/vk/messages/deleteConversation/) - Удаляет все личные сообщения в диалоге.
(Устаревший) [Messages.DeleteDialog](https://vknet.github.io/vk/messages/deleteDialog/) - Удаляет все личные сообщения в диалоге.
[Messages.DenyMessagesFromGroup](https://vknet.github.io/vk/messages/denyMessagesFromGroup/) - !!Позволяет запретить отправку сообщений от сообщества текущему пользователю.
[Messages.Edit](https://vknet.github.io/vk/messages/edit/) - !!Редактирует сообщение.
[Messages.EditChat](https://vknet.github.io/vk/messages/editChat/) - Изменяет название беседы.
(Устаревший) [Messages.Get](https://vknet.github.io/vk/messages/get/) - Возвращает список входящих либо исходящих личных сообщений текущего пользователя.
[Messages.GetByConversationMessageId](https://vknet.github.io/vk/messages/getByConversationMessageId/) - !!Возвращает сообщения по их идентификаторам в рамках беседы.
[Messages.GetById](https://vknet.github.io/vk/messages/getByConversationMessageId/) - !!Возвращает сообщения по их идентификаторам в рамках беседы.
[Messages.GetChat](https://vknet.github.io/vk/messages/getChat/) - Возвращает информацию о беседе.
(Устаревший) [Messages.GetChatUsers](https://vknet.github.io/vk/messages/getChatUsers/) - Позволяет получить список пользователей мультидиалога по его id.
[Messages.GetChatPreview](https://vknet.github.io/vk/messages/getChatPreview/) - !!Получает данные для превью чата с приглашением по ссылке.
[Messages.GetConversationMembers](https://vknet.github.io/vk/messages/getConversationMembers/) - Позволяет получить список участников беседы.
[Messages.GetConversations](https://vknet.github.io/vk/messages/getConversations/) - Возвращает список бесед пользователя.
[Messages.GetConversationsById](https://vknet.github.io/vk/messages/getConversationsById/) - Возвращает список бесед пользователя.
(Устаревший) [Messages.GetDialogs](https://vknet.github.io/vk/messages/getDialogs/) - Возвращает список диалогов текущего пользователя.
[Messages.GetHistory](https://vknet.github.io/vk/messages/getHistory/) - Возвращает историю сообщений для указанного пользователя.
[Messages.GetHistoryAttachments](https://vknet.github.io/vk/messages/getHistoryAttachments/) - !!Возвращает материалы диалога или беседы.
[Messages.GetImportantMessages](https://vknet.github.io/vk/messages/getImportantMessages/) - !!Возвращает список важных сообщений пользователя.
[Messages.GetInviteLink](https://vknet.github.io/vk/messages/getInviteLink/) - !!Получает ссылку для приглашения пользователя в беседу.
[Messages.GetLastActivity](https://vknet.github.io/vk/messages/getLastActivity/) - Возвращает текущий статус и дату последней активности указанного пользователя.
[Messages.GetLongPollHistory](https://vknet.github.io/vk/messages/getLongPollHistory/) - Возвращает обновления в личных сообщениях пользователя.
[Messages.GetLongPollServer](https://vknet.github.io/vk/messages/getLongPollServer/) - Возвращает данные, необходимые для подключения к Long Poll серверу.
[Messages.IsMessagesFromGroupAllowed](https://vknet.github.io/vk/messages/isMessagesFromGroupAllowed/) - !!Возвращает информацию о том, разрешена ли отправка сообщений от сообщества пользователю.
[Messages.JoinChatByInviteLink](https://vknet.github.io/vk/messages/joinChatByInviteLink/) - !!Позволяет присоединиться к чату по ссылке-приглашению.
[Messages.MarkAsAnsweredConversation](https://vknet.github.io/vk/messages/markAsAnsweredConversation/) - !!Помечает беседу как отвеченную либо снимает отметку.
[Messages.MarkAsImportant](https://vknet.github.io/vk/messages/markAsImportant/) - !!Помечает сообщения как важные либо снимает отметку.
[Messages.MarkAsImportantConversation](https://vknet.github.io/vk/messages/markAsImportantConversation/) - !!Помечает беседу как важную либо снимает отметку.
[Messages.MarkAsRead](https://vknet.github.io/vk/messages/markAsRead/) - Помечает сообщения как прочитанные.
[Messages.Pin](https://vknet.github.io/vk/messages/pin/) - !!Закрепляет сообщение.
[Messages.RemoveChatUser](https://vknet.github.io/vk/messages/removeChatUser/) - Исключает из мультидиалога пользователя, если текущий пользователь был создателем беседы либо пригласил исключаемого пользователя.
[Messages.Restore](https://vknet.github.io/vk/messages/restore/) - Восстанавливает удаленное сообщение.
[Messages.Search](https://vknet.github.io/vk/messages/search/) - Возвращает список найденных личных сообщений текущего пользователя по введенной строке поиска.
(Устаревший) [Messages.SearchDialogs](https://vknet.github.io/vk/messages/searchDialogs/) - Возвращает список найденных диалогов текущего пользователя по введенной строке поиска.
[Messages.SearchConversations](https://vknet.github.io/vk/messages/searchConversations/) - Позволяет искать диалоги.
[Messages.Send](https://vknet.github.io/vk/messages/send/) - Отправляет сообщение.
[Messages.SetActivity](https://vknet.github.io/vk/messages/setActivity/) - Изменяет статус набора текста пользователем в диалоге.
[Messages.SetChatPhoto](https://vknet.github.io/vk/messages/setChatPhoto/) - Позволяет установить фотографию мультидиалога, загруженную с помощью метода pho/tos.getChatUploadServer.
[Messages.Unpin](https://vknet.github.io/vk/messages/unpin/) - !!Открепляет сообщение.
Стена
[Wall.CloseComments](https://vknet.github.io/vk/wall/closeComments/) - !!Выключает комментирование записи.
(Устаревший метод) [Wall.AddComment](https://vknet.github.io/vk/wall/addComment/) - Добавляет комментарий к записи на стене пользователя или сообщества.
[Wall.CreateComment](https://vknet.github.io/vk/wall/createComment/) - !!Добавляет комментарий к записи на стене.
[Wall.Delete](https://vknet.github.io/vk/wall/delete/) - Удаляет запись со стены.
[Wall.DeleteComment](https://vknet.github.io/vk/wall/deleteComment/) - Удаляет комментарий текущего пользователя к записи на своей или чужой стене.
[Wall.Edit](https://vknet.github.io/vk/wall/edit/) - Редактирует запись на стене.
[Wall.EditAdsStealth](https://vknet.github.io/vk/wall/editAdsStealth/) - !!Позволяет отредактировать скрытую запись.
[Wall.EditComment](https://vknet.github.io/vk/wall/editComment/) - Редактирует комментарий на стене пользователя или сообщества.
[Wall.Get](https://vknet.github.io/vk/wall/get/) - Возвращает список записей со стены пользователя или сообщества.
[Wall.GetById](https://vknet.github.io/vk/wall/getById/) - Возвращает список записей со стен пользователей или сообществ по их идентификаторам.
[Wall.GetComments](https://vknet.github.io/vk/wall/getComments/) - Возвращает список комментариев к записи на стене.
[Wall.GetReposts](https://vknet.github.io/vk/wall/getReposts/) - Позволяет получать список репостов заданной записи.
[Wall.OpenComments](https://vknet.github.io/vk/wall/openComments/) - !!Включает комментирование записи
[Wall.Pin](https://vknet.github.io/vk/wall/pin/) - Закрепляет запись на стене (запись будет отображаться выше остальных).
[Wall.Post](https://vknet.github.io/vk/wall/post/) - Публикует новую запись на своей или чужой стене.
[Wall.PostAdsStealth](https://vknet.github.io/vk/wall/postAdsStealth/) - !!Позволяет создать скрытую запись, которая не попадает на стену сообщества и в дальнейшем может быть использована для создания рекламного объявления типа “Запись в сообществе”.
[Wall.ReportComment](https://vknet.github.io/vk/wall/reportComment/) - Позволяет пожаловаться на комментарий к записи.
[Wall.ReportPost](https://vknet.github.io/vk/wall/reportPost/) - Позволяет пожаловаться на запись.
[Wall.Repost](https://vknet.github.io/vk/wall/repost/) - Копирует объект на стену пользователя или сообщества.
[Wall.Restore](https://vknet.github.io/vk/wall/restore/) - Восстанавливает удаленную запись на стене пользователя или сообщества.
[Wall.RestoreComment](https://vknet.github.io/vk/wall/restoreComment/) - Восстанавливает комментарий текущего пользователя к записи на своей или чужой стене.
[Wall.Search](https://vknet.github.io/vk/wall/search/) - Метод, позволяющий осуществлять поиск по стенам пользователей.
[Wall.Unpin](https://vknet.github.io/vk/wall/unpin/) - Отменяет закрепление записи на стене.
Статус
[Status.Get](https://vknet.github.io/vk/status/get/) - Получает статус пользователя.
[Status.Set](https://vknet.github.io/vk/status/set/) - Устанавливает статус текущему пользователю.
Фотографии
[Photos.ConfirmTag](https://vknet.github.io/vk/photos/confirmTag/) - Подтверждает отметку на фотографии.
[Photos.Copy](https://vknet.github.io/vk/photos/copy/) - Позволяет скопировать фотографию в альбом “Сохраненные фотографии”.
[Photos.CreateAlbum](https://vknet.github.io/vk/photos/createAlbum/) - Создает пустой альбом для фотографий.
[Photos.CreateComment](https://vknet.github.io/vk/photos/createComment/) - Создает новый комментарий к фотографии.
[Photos.Delete](https://vknet.github.io/vk/photos/delete/) - Удаление фотографии на сайте.
[Photos.DeleteAlbum](https://vknet.github.io/vk/photos/deleteAlbum/) - Удаляет указанный альбом для фотографий у текущего пользователя.
[Photos.DeleteComment](https://vknet.github.io/vk/photos/deleteComment/) - Удаляет комментарий к фотографии.
[Photos.Edit](https://vknet.github.io/vk/photos/edit/) - Изменяет описание у выбранной фотографии.
[Photos.EditAlbum](https://vknet.github.io/vk/photos/editAlbum/) - Редактирует данные альбома для фотографий пользователя.
[Photos.EditComment](https://vknet.github.io/vk/photos/editComment/) - Изменяет текст комментария к фотографии.
[Photos.Get](https://vknet.github.io/vk/photos/get/) - Возвращает список фотографий в альбоме.
[Photos.GetAlbums](https://vknet.github.io/vk/photos/getAlbums/) - Возвращает список альбомов пользователя или сообщества.
[Photos.GetAlbumsCount](https://vknet.github.io/vk/photos/getAlbumsCount/) - Возвращает количество доступных альбомов пользователя или сообщества.
[Photos.GetAll](https://vknet.github.io/vk/photos/getAll/) - Возвращает все фотографии пользователя или сообщества в антихронологическом порядке.
[Photos.GetAllComments](https://vknet.github.io/vk/photos/getAllComments/) - Возвращает отсортированный в антихронологическом порядке список всех комментариев к конкретному альбому или ко всем альбомам пользователя.
[Photos.GetById](https://vknet.github.io/vk/photos/getById/) - Возвращает информацию о фотографиях по их идентификаторам.
[Photos.GetChatUploadServer](https://vknet.github.io/vk/photos/getChatUploadServer/) - Позволяет получить адрес для загрузки фотографий мультидиалогов.
[Photos.GetComments](https://vknet.github.io/vk/photos/getComments/) - Возвращает список комментариев к фотографии.
[Photos.GetMarketAlbumUploadServer](https://vknet.github.io/vk/photos/getMarketAlbumUploadServer/) - Возвращает адрес сервера для загрузки фотографии подборки товаров в сообществе.
[Photos.GetMarketUploadServer](https://vknet.github.io/vk/photos/getMarketUploadServer/) - Возвращает адрес сервера для загрузки фотографии товаров сообщества.
[Photos.GetMessagesUploadServer](https://vknet.github.io/vk/photos/getMessagesUploadServer/) - Возвращает адрес сервера для загрузки фотографии в личное сообщение пользователю.
[Photos.GetNewTags](https://vknet.github.io/vk/photos/getNewTags/) - Возвращает список фотографий, на которых есть непросмотренные отметки.
[Photos.GetOwnerCoverPhotoUploadServer](https://vknet.github.io/vk/photos/getOwnerCoverPhotoUploadServer/) - Получает адрес для загрузки обложки сообщества.
[Photos.GetOwnerPhotoUploadServer](https://vknet.github.io/vk/photos/getOwnerPhotoUploadServer/) - Возвращает адрес сервера для загрузки главной фотографии на страницу пользователя или сообщества.
[Photos.GetTags](https://vknet.github.io/vk/photos/getTags/) - Возвращает список отметок на фотографии.
[Photos.GetUploadServer](https://vknet.github.io/vk/photos/getUploadServer/) - Возвращает адрес сервера для загрузки фотографий.
[Photos.GetUserPhotos](https://vknet.github.io/vk/photos/getUserPhotos/) - Возвращает список фотографий, на которых отмечен пользователь.
[Photos.GetWallUploadServer](https://vknet.github.io/vk/photos/getWallUploadServer/) - Возвращает адрес сервера для загрузки фотографии на стену пользователя или сообщества.
[Photos.Move](https://vknet.github.io/vk/photos/move/) - Переносит фотографию из одного альбома в другой.
[Photos.MakeCover](https://vknet.github.io/vk/photos/makeCover/) - Делает фотографию обложкой альбома.
[Photos.PutTag](https://vknet.github.io/vk/photos/putTag/) - Добавляет отметку на фотографию.
[Photos.RemoveTag](https://vknet.github.io/vk/photos/removeTag/) - Удаляет отметку с фотографии.
[Photos.ReorderAlbums](https://vknet.github.io/vk/photos/reorderAlbums/) - Меняет порядок альбома в списке альбомов пользователя.
[Photos.ReorderPhotos](https://vknet.github.io/vk/photos/reorderPhotos/) - Меняет порядок фотографии в списке фотографий альбома пользователя.
[Photos.Report](https://vknet.github.io/vk/photos/report/) - Позволяет пожаловаться на фотографию.
[Photos.ReportComment](https://vknet.github.io/vk/photos/reportComment/) - Позволяет пожаловаться на комментарий к фотографии.
[Photos.Restore](https://vknet.github.io/vk/photos/restore/) - Восстанавливает удаленную фотографию.
[Photos.RestoreComment](https://vknet.github.io/vk/photos/restoreComment/) - Восстанавливает удаленный комментарий к фотографии.
[Photos.Save](https://vknet.github.io/vk/photos/save/) - Сохраняет фотографии после успешной загрузки.
[Photos.SaveMarketAlbumPhoto](https://vknet.github.io/vk/photos/saveMarketAlbumPhoto/) - Сохраняет фотографии после успешной загрузки на URI, полученный методом ph/otos.getMarketAlbumUploadServer.
[Photos.SaveMarketPhoto](https://vknet.github.io/vk/photos/saveMarketPhoto/) - Сохраняет фотографии после успешной загрузки на URI, полученный методом ph/otos.getMarketUploadServer.
[Photos.SaveMessagesPhoto](https://vknet.github.io/vk/photos/saveMessagesPhoto/) - Сохраняет фотографию после успешной загрузки на URI, полученный методом ph/otos.getMessagesUploadServer.
[Photos.SaveOwnerCoverPhoto](https://vknet.github.io/vk/photos/saveOwnerCoverPhoto/) - Сохраняет изображение для обложки сообщества после успешной загрузки.
[Photos.SaveOwnerPhoto](https://vknet.github.io/vk/photos/saveOwnerPhoto/) - Позволяет сохранить главную фотографию пользователя или сообщества.
[Photos.SaveWallPhoto](https://vknet.github.io/vk/photos/saveWallPhoto/) - Сохраняет фотографии после успешной загрузки на URI, полученный методом ph/ otos.getWallUploadServer.
[Photos.Search](https://vknet.github.io/vk/photos/search/) - Осуществляет поиск изображений по местоположению или описанию.
Видео
[Video.Add](https://vknet.github.io/vk/video/add/) - Добавляет видеозапись в список пользователя.
[Video.AddAlbum](https://vknet.github.io/vk/video/addAlbum/) - Создает пустой альбом видеозаписей.
[Video.AddToAlbum](https://vknet.github.io/vk/video/addToAlbum/) - Позволяет добавить видеозапись в альбом.
[Video.CreateComment](https://vknet.github.io/vk/video/createComment/) - Cоздает новый комментарий к видеозаписи.
[Video.Delete](https://vknet.github.io/vk/video/delete/) - Удаляет видеозапись со страницы пользователя.
[Video.DeleteAlbum](https://vknet.github.io/vk/video/deleteAlbum/) - Удаляет альбом видеозаписей.
[Video.DeleteComment](https://vknet.github.io/vk/video/deleteComment/) - Удаляет комментарий к видеозаписи.
[Video.Edit](https://vknet.github.io/vk/video/edit/) - Редактирует данные видеозаписи.
[Video.EditAlbum](https://vknet.github.io/vk/video/editAlbum/) - Редактирует название альбома видеозаписей.
[Video.EditComment](https://vknet.github.io/vk/video/editComment/) - Изменяет текст комментария к видеозаписи.
[Video.Get](https://vknet.github.io/vk/video/get/) - Возвращает информацию о видеозаписях.
[Video.GetAlbumById](https://vknet.github.io/vk/video/getAlbumById/) - Позволяет получить информацию об альбоме с видео.
[Video.GetAlbums](https://vknet.github.io/vk/video/getAlbums/) - Возвращает список альбомов видеозаписей пользователя или сообщества.
[Video.GetAlbumsByVideo](https://vknet.github.io/vk/video/getAlbumsByVideo/) - Возвращает список альбомов, в которых находится видеозапись.
(Устаревший) [Video.GetCatalog](https://vknet.github.io/vk/video/getCatalog/) - Позволяет получить представление каталога видео.
(Устаревший) [Video.GetCatalogSection](https://vknet.github.io/vk/video/getCatalogSection/) - Позволяет получить отдельный блок видеокаталога.
[Video.GetComments](https://vknet.github.io/vk/video/getComments/) - Возвращает список комментариев к видеозаписи.
(Устаревший) [Video.HideCatalogSection](https://vknet.github.io/vk/video/hideCatalogSection/) - Скрывает для пользователя раздел видеокаталога.
[Video.RemoveFromAlbum](https://vknet.github.io/vk/video/removeFromAlbum/) - Позволяет убрать видеозапись из альбома.
(Устаревший) [Video.RemoveTag](https://vknet.github.io/vk/video/removeTag/) - Удаляет отметку с видеозаписи.
[Video.ReorderAlbums](https://vknet.github.io/vk/video/reorderAlbums/) - Позволяет изменить порядок альбомов с видео.
[Video.ReorderVideos](https://vknet.github.io/vk/video/reorderVideos/) - Позволяет переместить видеозапись в альбоме.
[Video.Report](https://vknet.github.io/vk/video/report/) - Позволяет пожаловаться на видеозапись.
[Video.ReportComment](https://vknet.github.io/vk/video/reportComment/) - Позволяет пожаловаться на комментарий к видеозаписи.
[Video.Restore](https://vknet.github.io/vk/video/restore/) - Восстанавливает удаленную видеозапись.
[Video.RestoreComment](https://vknet.github.io/vk/video/restoreComment/) - Восстанавливает удаленный комментарий к видеозаписи.
[Video.Save](https://vknet.github.io/vk/video/save/) - Возвращает адрес сервера (необходимый для загрузки) и данные видеозаписи.
[Video.Search](https://vknet.github.io/vk/video/search/) - Возвращает список видеозаписей в соответствии с заданным критерием поиска.
Закладки
[Fave.AddArticle](https://vknet.github.io/vk/fave/addArticle/) - Добавляет статью в закладки.
(Устаревший) [Fave.AddGroup](https://vknet.github.io/vk/fave/addGroup/) - Добавляет сообщество в закладки.
[Fave.AddLink](https://vknet.github.io/vk/fave/addLink/) - Добавляет ссылку в закладки.
[Fave.AddPage](https://vknet.github.io/vk/fave/addPage/) - Добавляет сообщество или пользователя в закладки.
[Fave.AddPost](https://vknet.github.io/vk/fave/addPost/) - Добавляет запись со стены пользователя или сообщества в закладки.
[Fave.AddProduct](https://vknet.github.io/vk/fave/addProduct/) - Добавляет товар в закладки.
[Fave.AddTag](https://vknet.github.io/vk/fave/addTag/) - Создает метку в закладки.
(Устаревший) [Fave.AddUser](https://vknet.github.io/vk/fave/addUser/) - Добавляет пользователя в закладки.
[Fave.AddVideo](https://vknet.github.io/vk/fave/addVideo/) - Добавляет видеозапись в закладки.
[Fave.EditTag](https://vknet.github.io/vk/fave/editTag/) - Редактирует метку.
[Fave.Get](https://vknet.github.io/vk/fave/get/) - Возвращает объекты, добавленные в закладки пользователя..
(Устаревший) [Fave.GetLinks](https://vknet.github.io/vk/fave/getLinks/) - Возвращает ссылки, добавленные в закладки текущим пользователем.
(Устаревший) [Fave.GetMarketItems](https://vknet.github.io/vk/fave/getMarketItems/) - Возвращает товары, добавленные в закладки текущим пользователем.
[Fave.GetPages](https://vknet.github.io/vk/fave/getPages/) - Возвращает страницы пользователей и сообществ, добавленных в закладки.
(Устаревший) [Fave.GetPhotos](https://vknet.github.io/vk/fave/getPhotos/) - Возвращает фотографии, на которых текущий пользователь поставил отметку “Мне нравится”.
(Устаревший) [Fave.GetPosts](https://vknet.github.io/vk/fave/getPosts/) - Возвращает записи, на которых текущий пользователь поставил отметку «Мне нравится».
[Fave.GetTags](https://vknet.github.io/vk/fave/getTags/) - Возвращает список меток в закладках.
(Устаревший) [Fave.GetUsers](https://vknet.github.io/vk/fave/getUsers/) - Возвращает список пользователей, добавленных текущим пользователем в закладки.
(Устаревший) [Fave.GetVideos](https://vknet.github.io/vk/fave/getVideos/) - Возвращает список видеозаписей, на которых текущий пользователь поставил отметку «Мне нравится».
[Fave.MarkSeen](https://vknet.github.io/vk/fave/markSeen/) - Отмечает закладки как просмотренные.
[Fave.RemoveArticle](https://vknet.github.io/vk/fave/removeArticle/) - Добавляет видеозапись в закладки.
(Устаревший) [Fave.RemoveGroup](https://vknet.github.io/vk/fave/removeGroup/) - Удаляет сообщество из закладок.
[Fave.RemoveLink](https://vknet.github.io/vk/fave/removeLink/) - Добавляет видеозапись в закладки.
[Fave.RemovePage](https://vknet.github.io/vk/fave/removePage/) - Добавляет видеозапись в закладки.
[Fave.RemovePost](https://vknet.github.io/vk/fave/removePost/) - Добавляет видеозапись в закладки.
[Fave.RemoveProduct](https://vknet.github.io/vk/fave/removeProduct/) - Добавляет видеозапись в закладки.
[Fave.RemoveTag](https://vknet.github.io/vk/fave/removeTag/) - Добавляет видеозапись в закладки.
(Устаревший) [Fave.RemoveUser](https://vknet.github.io/vk/fave/removeUser/) - Удаляет пользователя из закладок.
[Fave.RemoveVideo](https://vknet.github.io/vk/fave/removeVideo/) - Добавляет видеозапись в закладки.
[Fave.ReorderTags](https://vknet.github.io/vk/fave/reorderTags/) - Добавляет видеозапись в закладки.
[Fave.SetPageTags](https://vknet.github.io/vk/fave/setPageTags/) - Добавляет видеозапись в закладки.
[Fave.SetTags](https://vknet.github.io/vk/fave/setTags/) - Добавляет видеозапись в закладки.
[Fave.TrackPageInteraction](https://vknet.github.io/vk/fave/trackPageInteraction/) - Добавляет видеозапись в закладки.
Служебные
[Utils.CheckLink](https://vknet.github.io/vk/utils/checkLink/) - Возвращает информацию о том, является ли внешняя ссылка заблокированной на сайте ВКонтакте.
[Utils.deleteFromLastShortened](https://vknet.github.io/vk/utils/deleteFromLastShortened/) - !!Удаляет сокращенную ссылку из списка пользователя.
[Utils.getLastShortenedLinks](https://vknet.github.io/vk/utils/getLastShortenedLinks/) - !!Получает список сокращенных ссылок для текущего пользователя.
[Utils.getLinkStats](https://vknet.github.io/vk/utils/getLinkStats/) - !!Возвращает статистику переходов по сокращенной ссылке.
[Utils.GetServerTime](https://vknet.github.io/vk/utils/getServerTime/) - Возвращает текущее время на сервере ВКонтакте.
[Utils.getShortLink](https://vknet.github.io/vk/utils/getShortLink/) - !!Позволяет получить URL, сокращенный с помощью vk.cc.
[Utils.ResolveScreenName](https://vknet.github.io/vk/utils/resolveScreenName/) - Определяет тип объекта (пользователь, сообщество, приложение) и его идентификатор по короткому имени screenName.
Данные ВК
[Database.GetChairs](https://vknet.github.io/vk/database/getChairs/) - Возвращает список кафедр университета по указанному факультету.
[Database.GetCities](https://vknet.github.io/vk/database/getCities/) - Возвращает список городов.
[Database.GetCitiesById](https://vknet.github.io/vk/database/getCitiesById/) - Возвращает информацию о городах по их идентификаторам.
[Database.GetCountries](https://vknet.github.io/vk/database/getCountries/) - Возвращает список стран.
[Database.GetCountriesById](https://vknet.github.io/vk/database/getCountriesById/) - Возвращает информацию о странах по их идентификаторам
[Database.GetFaculties](https://vknet.github.io/vk/database/getFaculties/) - Возвращает список факультетов.
[Database.GetMetroStations](https://vknet.github.io/vk/database/getMetroStations/) - Возвращает список станций метро.
[Database.getMetroStationsById](https://vknet.github.io/vk/database/getMetroStationsById/) - Возвращает информацию об одной или нескольких станциях метро по их идентификаторам.
[Database.GetRegions](https://vknet.github.io/vk/database/getRegions/) - Возвращает список регионов.
[Database.GetSchoolClasses](https://vknet.github.io/vk/database/getSchoolClasses/) - Возвращает список классов, характерных для школ определенной страны.
[Database.GetSchools](https://vknet.github.io/vk/database/getSchools/) - Возвращает список школ.
(Устаревший) [Database.GetStreetsById](https://vknet.github.io/vk/database/getStreetsById/) - Возвращает информацию об улицах по их идентификаторам (id).
[Database.GetUniversities](https://vknet.github.io/vk/database/getUniversities/) - Возвращает список высших учебных заведений.
Новости
[Newsfeed.AddBan](https://vknet.github.io/vk/newsfeed/addBan/) - Запрещает показывать новости от заданных пользователей и групп в ленте новостей текущего пользователя.
[Newsfeed.DeleteBan](https://vknet.github.io/vk/newsfeed/deleteBan/) - Разрешает показывать новости от заданных пользователей и групп в ленте новостей текущего пользователя.
[Newsfeed.DeleteList](https://vknet.github.io/vk/newsfeed/deleteList/) - Метод позволяет удалить пользовательский список новостей
[Newsfeed.Get](https://vknet.github.io/vk/newsfeed/get/) - Возвращает данные, необходимые для показа списка новостей для текущего пользователя.
[Newsfeed.GetBanned](https://vknet.github.io/vk/newsfeed/getBanned/) - Возвращает список пользователей и групп, которые текущий пользователь скрыл из ленты новостей.
[Newsfeed.GetComments](https://vknet.github.io/vk/newsfeed/getComments/) - Возвращает данные, необходимые для показа раздела комментариев в новостях пользователя.
[Newsfeed.GetLists](https://vknet.github.io/vk/newsfeed/getLists/) - Возвращает пользовательские списки новостей.
[Newsfeed.GetMentions](https://vknet.github.io/vk/newsfeed/getMentions/) - Возвращает список записей пользователей на своих стенах, в которых упоминается указанный пользователь.
[Newsfeed.GetRecommended](https://vknet.github.io/vk/newsfeed/getRecommended/) - Получает список новостей, рекомендованных пользователю.
[Newsfeed.GetSuggestedSources](https://vknet.github.io/vk/newsfeed/getSuggestedSources/) - Возвращает сообщества и пользователей, на которые текущему пользователю рекомендуется подписаться.
[Newsfeed.IgnoreItem](https://vknet.github.io/vk/newsfeed/ignoreItem/) - Позволяет скрыть объект из ленты новостей.
[Newsfeed.SaveList](https://vknet.github.io/vk/newsfeed/saveList/) - Метод позволяет создавать или редактировать пользовательские списки для просмотра новостей.
[Newsfeed.Search](https://vknet.github.io/vk/newsfeed/search/) - Возвращает результаты поиска по статусам. Новости возвращаются в порядке от более новых к более старым.
[Newsfeed.UnignoreItem](https://vknet.github.io/vk/newsfeed/unignoreItem/) - Позволяет вернуть ранее скрытый объект в ленту новостей.
[Newsfeed.Unsubscribe](https://vknet.github.io/vk/newsfeed/unsubscribe/) - Отписывает текущего пользователя от комментариев к заданному объекту.
Мне нравится
[Likes.Add](https://vknet.github.io/vk/likes/add/) - Добавляет указанный объект в список Мне нравится текущего пользователя.
[Likes.Delete](https://vknet.github.io/vk/likes/delete/) - Удаляет указанный объект из списка Мне нравится текущего пользователя.
[Likes.GetList](https://vknet.github.io/vk/likes/getList/) - Получает список идентификаторов пользователей, которые добавили заданный объект в свой список Мне нравится.
[Likes.IsLiked](https://vknet.github.io/vk/likes/isLiked/) - Проверяет, находится ли объект в списке Мне нравится заданного пользователя.
Авторизация
[Auth.CheckPhone](https://vknet.github.io/vk/auth/checkPhone/) - Проверяет правильность введённого номера.
[Auth.Restore](https://vknet.github.io/vk/auth/restore/) - Позволяет восстановить доступ к аккаунту, используя код, полученный через SMS. Данный метод доступен только приложениям, имеющим доступ к Прямой авторизации.
(Устаревший) [Auth.Signup](https://vknet.github.io/vk/auth/signup/) - Регистрирует нового пользователя по номеру телефона.
(Устаревший) [Auth.Confirm](https://vknet.github.io/vk/auth/confirm/) - Завершает регистрацию нового пользователя, начатую методом auth.signup, по коду, полученному через SMS.
Статистика
[Stats.Get](https://vknet.github.io/vk/stats/get/) - Возвращает статистику сообщества или приложения.
[Stats.GetPostReach](https://vknet.github.io/vk/stats/getPostReach/) - Возвращает статистику для записи на стене.
[Stats.TrackVisitor](https://vknet.github.io/vk/stats/trackVisitor/) - Добавляет данные о текущем сеансе в статистику посещаемости приложения.
Подарки
[Gifts.Get](https://vknet.github.io/vk/gifts/get/) - Возвращает список полученных подарков пользователя.
Страницы
[Pages.ClearCache](https://vknet.github.io/vk/pages/clearCache/) - Позволяет очистить кеш отдельных внешних страниц, которые могут быть прикреплены к записям ВКонтакте. После очистки кеша при последующем прикреплении ссылки к записи, данные о странице будут обновлены.
[Pages.Get](https://vknet.github.io/vk/pages/get/) - Возвращает информацию о вики-странице.
[Pages.GetHistory](https://vknet.github.io/vk/pages/getHistory/) - Возвращает список всех старых версий вики-страницы.
[Pages.GetTitles](https://vknet.github.io/vk/pages/getTitles/) - Возвращает список вики-страниц в группе.
[Pages.GetVersion](https://vknet.github.io/vk/pages/getVersion/) - Возвращает текст одной из старых версий страницы.
[Pages.ParseWiki](https://vknet.github.io/vk/pages/parseWiki/) - Возвращает html-представление вики-разметки.
[Pages.Save](https://vknet.github.io/vk/pages/save/) - Сохраняет текст вики-страницы.
[Pages.SaveAccess](https://vknet.github.io/vk/pages/saveAccess/) - Сохраняет новые настройки доступа на чтение и редактирование вики-страницы.
Документы
[Docs.Add](https://vknet.github.io/vk/docs/add/) - Копирует документ в документы текущего пользователя.
[Docs.Delete](https://vknet.github.io/vk/docs/delete/) - Удаляет документ пользователя или группы.
[Docs.Edit](https://vknet.github.io/vk/docs/edit/) - Редактирует документ пользователя или группы.
[Docs.Get](https://vknet.github.io/vk/docs/get/) - Возвращает расширенную информацию о документах пользователя или сообщества.
[Docs.GetById](https://vknet.github.io/vk/docs/getById/) - Возвращает информацию о документах по их идентификаторам.
[Docs.GetMessagesUploadServer](https://vknet.github.io/vk/docs/getMessagesUploadServer/) - !!Получает адрес сервера для загрузки документа в личное сообщение.
[Docs.GetTypes](https://vknet.github.io/vk/docs/getTypes/) - Возвращает доступные типы документы для пользователя
[Docs.GetUploadServer](https://vknet.github.io/vk/docs/getUploadServer/) - Возвращает адрес сервера для загрузки документов.
[Docs.GetWallUploadServer](https://vknet.github.io/vk/docs/getWallUploadServer/) - Возвращает адрес сервера для загрузки документов в папку Отправленные, для последующей отправки документа на стену или личным сообщением.
[Docs.Save](https://vknet.github.io/vk/docs/save/) - Сохраняет документ после его успешной загрузки на сервер.
[Docs.Search](https://vknet.github.io/vk/docs/search/) - Возвращает результаты поиска по документам.
Приложения
[Apps.DeleteAppRequests](https://vknet.github.io/vk/apps/deleteAppRequests/) - Удаляет все уведомления о запросах, отправленных из текущего приложения
[Apps.Get](https://vknet.github.io/vk/apps/get/) - Возвращает данные о запрошенном приложении на платформе ВКонтакте
[Apps.GetCatalog](https://vknet.github.io/vk/apps/getCatalog/) - Возвращает список приложений, доступных для пользователей сайта через каталог приложений.
[Apps.GetFriendsList](https://vknet.github.io/vk/apps/getFriendsList/) - Создает список друзей, который будет использоваться при отправке пользователем приглашений в приложение и игровых запросов.
[Apps.GetLeaderboard](https://vknet.github.io/vk/apps/getLeaderboard/) - Возвращает рейтинг пользователей в игре.
[Apps.GetScopes](https://vknet.github.io/vk/apps/getScopes/) - !!Нет данных.
[Apps.GetScore](https://vknet.github.io/vk/apps/getScore/) - Метод возвращает количество очков пользователя в этой игре.
[Apps.PromoHasActiveGift](https://vknet.github.io/vk/apps/promoHasActiveGift/) - Проверяет есть ли у пользователя подарок в игре.
[Apps.PromoUseGift](https://vknet.github.io/vk/apps/promoUseGift/) - Использовать подарок, полученный пользователем в промо-акции.
[Apps.SendRequest](https://vknet.github.io/vk/apps/sendRequest/) - Позволяет отправить запрос другому пользователю в приложении, использующем авторизацию ВКонтакте.
Товары
[Market.Add](https://vknet.github.io/vk/market/add/) - Добавляет новый товар.
[Market.AddAlbum](https://vknet.github.io/vk/market/addAlbum/) - Добавляет новую подборку с товарами.
[Market.AddToAlbum](https://vknet.github.io/vk/market/addToAlbum/) - Добавляет товар в одну или несколько выбранных подборок.
[Market.CreateComment](https://vknet.github.io/vk/market/createComment/) - Создает новый комментарий к товару.
[Market.Delete](https://vknet.github.io/vk/market/delete/) - Удаляет товар.
[Market.DeleteAlbum](https://vknet.github.io/vk/market/deleteAlbum/) - Удаляет подборку с товарами.
[Market.DeleteComment](https://vknet.github.io/vk/market/deleteComment/) - Удаляет комментарий к товару.
[Market.Edit](https://vknet.github.io/vk/market/edit/) - Редактирует товар.
[Market.EditAlbum](https://vknet.github.io/vk/market/editAlbum/) - Редактирует подборку с товарами.
[Market.EditComment](https://vknet.github.io/vk/market/editComment/) - Изменяет текст комментария к товару.
[Market.Get](https://vknet.github.io/vk/market/get/) - Возвращает список товаров в сообществе.
[Market.GetAlbums](https://vknet.github.io/vk/market/getAlbums/) - Возвращает список подборок с товарами.
[Market.GetAlbumById](https://vknet.github.io/vk/market/getAlbumById/) - Возвращает данные подборки с товарами.
[Market.GetById](https://vknet.github.io/vk/market/getById/) - Возвращает информацию о товарах по идентификаторам.
[Market.GetCategories](https://vknet.github.io/vk/market/getCategories/) - Возвращает список категорий для товаров.
[Market.GetComments](https://vknet.github.io/vk/market/getComments/) - Возвращает список комментариев к товару.
[Market.RemoveFromAlbum](https://vknet.github.io/vk/market/removeFromAlbum/) - Удаляет товар из одной или нескольких выбранных подборок.
[Market.ReorderAlbums](https://vknet.github.io/vk/market/reorderAlbums/) - Изменяет положение подборки с товарами в списке.
[Market.ReorderItems](https://vknet.github.io/vk/market/reorderItems/) - Изменяет положение товара в подборке.
[Market.Report](https://vknet.github.io/vk/market/report/) - Позволяет отправить жалобу на товар.
[Market.ReportComment](https://vknet.github.io/vk/market/reportComment/) - Позволяет оставить жалобу на комментарий к товару.
[Market.Restore](https://vknet.github.io/vk/market/restore/) - Восстанавливает удаленный товар.
[Market.RestoreComment](https://vknet.github.io/vk/market/restoreComment/) - Восстанавливает удаленный комментарий к товару.
[Market.Search](https://vknet.github.io/vk/market/search/) - Ищет товары в каталоге сообщества.
Аккаунт
[Account.Ban](https://vknet.github.io/vk/account/ban/) - Добавляет пользователя или группу в черный список.
[Account.ChangePassword](https://vknet.github.io/vk/account/changePassword/) - Позволяет сменить пароль пользователя после успешного восстановления доступа к аккаунту через СМС, используя метод auth.restore.
[Account.GetActiveOffers](https://vknet.github.io/vk/account/getActiveOffers/) - Возвращает список активных рекламных предложений (офферов), выполнив которые пользователь сможет получить соответствующее количество голосов на свой счёт внутри приложения.
[Account.GetAppPermissions](https://vknet.github.io/vk/account/getAppPermissions/) - Получает настройки текущего пользователя в данном приложении.
[Account.GetBanned](https://vknet.github.io/vk/account/getBanned/) - Возвращает список пользователей, находящихся в черном списке.
[Account.GetCounters](https://vknet.github.io/vk/account/getCounters/) - Возвращает ненулевые значения счетчиков пользователя.
[Account.GetInfo](https://vknet.github.io/vk/account/getInfo/) - Возвращает информацию о текущем аккаунте.
[Account.GetProfileInfo](https://vknet.github.io/vk/account/getProfileInfo/) - Возвращает информацию о текущем профиле.
[Account.GetPushSettings](https://vknet.github.io/vk/account/getPushSettings/) - Позволяет получать настройки Push уведомлений.
[Account.RegisterDevice](https://vknet.github.io/vk/account/registerDevice/) - Подписывает устройство на базе iOS, Android или Windows Phone на получение Push-уведомлений.
[Account.SaveProfileInfo](https://vknet.github.io/vk/account/saveProfileInfo/) - Редактирует информацию текущего профиля.
[Account.SetInfo](https://vknet.github.io/vk/account/setInfo/) - Позволяет редактировать информацию о текущем аккаунте.
[Account.SetNameInMenu](https://vknet.github.io/vk/account/setNameInMenu/) - Устанавливает короткое название приложения (до 17 символов), которое выводится пользователю в левом меню.
[Account.SetOffline](https://vknet.github.io/vk/account/setOffline/) - Помечает текущего пользователя как offline.
[Account.SetOnline](https://vknet.github.io/vk/account/setOnline/) - Помечает текущего пользователя как online на 15 минут.
[Account.SetPushSettings](https://vknet.github.io/vk/account/setPushSettings/) - Изменяет настройку Push-уведомлений.
[Account.SetSilenceMode](https://vknet.github.io/vk/account/setSilenceMode/) - Отключает push-уведомления на заданный промежуток времени.
[Account.Unban](https://vknet.github.io/vk/account/unban/) - Убирает пользователя из черного списка.
[Account.UnregisterDevice](https://vknet.github.io/vk/account/unregisterDevice/) - Отписывает устройство от Push уведомлений.
Рекламный Кабинет
[Ads.AddOfficeUsers](https://vknet.github.io/vk/ads/addOfficeUsers/) - Добавляет администраторов и/или наблюдателей в рекламный кабинет.
[Ads.CheckLink](https://vknet.github.io/vk/ads/checkLink/) - Проверяет ссылку на рекламируемый объект.
[Ads.CreateAds](https://vknet.github.io/vk/ads/createAds/) - Создает рекламные объявления.
[Ads.CreateCampaigns](https://vknet.github.io/vk/ads/createCampaigns/) - Создает рекламные кампании.
[Ads.CreateClients](https://vknet.github.io/vk/ads/createClients/) - оздаёт клиентов рекламного агентства.
[Ads.CreateLookalikeRequest](https://vknet.github.io/vk/ads/createLookalikeRequest/) - Создаёт запрос на поиск похожей аудитории.
[Ads.CreateTargetGroup](https://vknet.github.io/vk/ads/createTargetGroup/) - Создает аудиторию для ретаргетинга рекламных объявлений на пользователей, которые посетили сайт рекламодателя (просмотрели информации о товаре, зарегистрировались и т.д.).
[Ads.CreateTargetPixel](https://vknet.github.io/vk/ads/createTargetPixel/) - Создаёт пиксель ретаргетинга.
[Ads.DeleteAds](https://vknet.github.io/vk/ads/deleteAds/) - Архивирует рекламные объявления.
[Ads.DeleteCampaigns](https://vknet.github.io/vk/ads/deleteCampaigns/) - Архивирует рекламные кампании.
[Ads.DeleteClients](https://vknet.github.io/vk/ads/deleteClients/) - Архивирует клиентов рекламного агентства.
[Ads.DeleteTargetGroup](https://vknet.github.io/vk/ads/deleteTargetGroup/) - Удаляет аудиторию ретаргетинга.
[Ads.DeleteTargetPixel](https://vknet.github.io/vk/ads/deleteTargetPixel/) - Удаляет пиксель ретаргетинга.
[Ads.GetAccounts](https://vknet.github.io/vk/ads/getAccounts/) - Возвращает список рекламных кабинетов.
[Ads.GetAds](https://vknet.github.io/vk/ads/getAds/) - Возвращает список рекламных объявлений.
[Ads.GetAdsLayout](https://vknet.github.io/vk/ads/getAdsLayout/) - Возвращает описания внешнего вида рекламных объявлений.
[Ads.GetAdsTargeting](https://vknet.github.io/vk/ads/getAdsTargeting/) - Возвращает параметры таргетинга рекламных объявлений
[Ads.GetBudget](https://vknet.github.io/vk/ads/getBudget/) - Возвращает текущий бюджет рекламного кабинета.
[Ads.GetCampaigns](https://vknet.github.io/vk/ads/getCampaigns/) - Возвращает список кампаний рекламного кабинета.
[Ads.GetCategories](https://vknet.github.io/vk/ads/getCategories/) - Позволяет получить возможные тематики рекламных объявлений.
[Ads.GetClients](https://vknet.github.io/vk/ads/getClients/) - Возвращает список клиентов рекламного агентства.
[Ads.GetDemographics](https://vknet.github.io/vk/ads/getDemographics/) - Возвращает демографическую статистику по рекламным объявлениям или кампаниям.
[Ads.GetFloodStats](https://vknet.github.io/vk/ads/getFloodStats/) - Возвращает информацию о текущем состоянии счетчика — количество оставшихся запусков методов и время до следующего обнуления счетчика в секундах.
[Ads.GetLookalikeRequests](https://vknet.github.io/vk/ads/getLookalikeRequests/) - Возвращает список запросов на поиск похожей аудитории.
[Ads.GetOfficeUsers](https://vknet.github.io/vk/ads/getOfficeUsers/) - Возвращает список администраторов и наблюдателей рекламного кабинета.
[Ads.GetPostsReach](https://vknet.github.io/vk/ads/getPostsReach/) - Возвращает подробную статистику по охвату рекламных записей из объявлений и кампаний для продвижения записей сообщества.
[Ads.GetRejectionReason](https://vknet.github.io/vk/ads/getRejectionReason/) - Возвращает причину, по которой указанному объявлению было отказано в прохождении премодерации.
[Ads.GetStatistics](https://vknet.github.io/vk/ads/getStatistics/) - Возвращает статистику показателей эффективности по рекламным объявлениям, кампаниям, клиентам или всему кабинету.
[Ads.GetSuggestions](https://vknet.github.io/vk/ads/getSuggestions/) - Возвращает набор подсказок для различных параметров таргетинга.
[Ads.GetTargetGroups](https://vknet.github.io/vk/ads/getTargetGroups/) - Возвращает список аудиторий ретаргетинга.
[Ads.GetTargetPixels](https://vknet.github.io/vk/ads/getTargetPixels/) - Возвращает список пикселей ретаргетинга.
[Ads.GetTargetingStats](https://vknet.github.io/vk/ads/getTargetingStats/) - Возвращает размер целевой аудитории таргетинга, а также рекомендованные значения CPC и CPM.
[Ads.GetUploadURL](https://vknet.github.io/vk/ads/getUploadURL/) - Возвращает URL-адрес для загрузки фотографии рекламного объявления.
[Ads.GetVideoUploadURL](https://vknet.github.io/vk/ads/getVideoUploadURL/) - Возвращает URL-адрес для загрузки видеозаписи рекламного объявления.
[Ads.ImportTargetContacts](https://vknet.github.io/vk/ads/importTargetContacts/) - Импортирует список контактов рекламодателя для учета зарегистрированных во ВКонтакте пользователей в аудитории ретаргетинга.
[Ads.RemoveOfficeUsers](https://vknet.github.io/vk/ads/removeOfficeUsers/) - Удаляет администраторов и/или наблюдателей из рекламного кабинета.
[Ads.RemoveTargetContacts](https://vknet.github.io/vk/ads/removeTargetContacts/) - Принимает запрос на исключение контактов рекламодателя из аудитории ретаргетинга.
[Ads.SaveLookalikeRequestResult](https://vknet.github.io/vk/ads/saveLookalikeRequestResult/) - Сохраняет результат поиска похожей аудитории.
[Ads.ShareTargetGroup](https://vknet.github.io/vk/ads/shareTargetGroup/) - Предоставляет доступ к аудитории ретаргетинга другому рекламному кабинету. В результате выполнения метода возвращается идентификатор аудитории для указанного кабинета.
[Ads.UpdateAds](https://vknet.github.io/vk/ads/updateAds/) - Редактирует рекламные объявления.
[Ads.UpdateCampaigns](https://vknet.github.io/vk/ads/updateCampaigns/) - Редактирует рекламные кампании.
[Ads.UpdateClients](https://vknet.github.io/vk/ads/updateClients/) - Редактирует клиентов рекламного агентства.
[Ads.UupdateTargetGroup](https://vknet.github.io/vk/ads/updateTargetGroup/) - Редактирует аудиторию ретаргетинга.
[Ads.UpdateTargetPixel](https://vknet.github.io/vk/ads/updateTargetPixel/) - Редактирует пиксель ретаргетинга.
Обсуждения
[Board.AddTopic](https://vknet.github.io/vk/board/addTopic/) - Создает новую тему в списке обсуждений группы.
[Board.CloseTopic](https://vknet.github.io/vk/board/closeTopic/) - Закрывает тему в списке обсуждений группы (в такой теме невозможно оставлять новые сообщения).
[Board.CreateComment](https://vknet.github.io/vk/board/createComment/) - Добавляет новый комментарий в обсуждении.
[Board.DeleteComment](https://vknet.github.io/vk/board/deleteComment/) - Удаляет сообщение темы в обсуждениях сообщества.
[Board.DeleteTopic](https://vknet.github.io/vk/board/deleteTopic/) - Удаляет тему в обсуждениях группы.
[Board.EditComment](https://vknet.github.io/vk/board/editComment/) - Редактирует одно из сообщений в обсуждении сообщества.
[Board.EditTopic](https://vknet.github.io/vk/board/editTopic/) - Изменяет заголовок темы в списке обсуждений группы.
[Board.FixTopic](https://vknet.github.io/vk/board/fixTopic/) - Закрепляет тему в списке обсуждений группы (такая тема при любой сортировке выводится выше остальных).
[Board.GetComments](https://vknet.github.io/vk/board/getComments/) - Возвращает список сообщений в указанной теме.
[Board.GetTopics](https://vknet.github.io/vk/board/getTopics/) - Возвращает список тем в обсуждениях указанной группы.
[Board.OpenTopic](https://vknet.github.io/vk/board/openTopic/) - Открывает ранее закрытую тему (в ней станет возможно оставлять новые сообщения).
[Board.RestoreComment](https://vknet.github.io/vk/board/restoreComment/) - Восстанавливает удаленное сообщение темы в обсуждениях группы.
[Board.UnfixTopic](https://vknet.github.io/vk/board/unFixTopic/) - Отменяет прикрепление темы в списке обсуждений группы (тема будет выводиться согласно выбранной сортировке).
Управление рекламными акциями (офферами)
[Leads.CheckUser](https://vknet.github.io/vk/leads/checkUser/) - Проверяет, доступна ли рекламная акция пользователю.
[Leads.Complete](https://vknet.github.io/vk/leads/complete/) - Завершает начатую пользователем рекламную акцию, используя сессию и секретный ключ.
[Leads.GetStats](https://vknet.github.io/vk/leads/getStats/) - Возвращает статистику по рекламной акции.
[Leads.GetUsers](https://vknet.github.io/vk/leads/getUsers/) - Возвращает список последних действий пользователей по рекламной акции.
[Leads.MetricHit](https://vknet.github.io/vk/leads/metricHit/) - Засчитывает событие метрики.
[Leads.Start](https://vknet.github.io/vk/leads/start/) - Создаёт новую сессию для прохождения рекламной акции для пользователя.
Заметки
[Notes.Add](https://vknet.github.io/vk/notes/add/) - Создает новую заметку у текущего пользователя.
[Notes.CreateComment](https://vknet.github.io/vk/notes/createComment/) - Добавляет новый комментарий к заметке.
[Notes.Delete](https://vknet.github.io/vk/notes/delete/) - Удаляет заметку текущего пользователя.
[Notes.DeleteComment](https://vknet.github.io/vk/notes/deleteComment/) - Удаляет комментарий к заметке.
[Notes.Edit](https://vknet.github.io/vk/notes/edit/) - Редактирует заметку текущего пользователя.
[Notes.EditComment](https://vknet.github.io/vk/notes/editComment/) - Редактирует указанный комментарий у заметки.
[Notes.Get](https://vknet.github.io/vk/notes/get/) - Возвращает список заметок, созданных пользователем.
[Notes.GetById](https://vknet.github.io/vk/notes/getById/) - Возвращает заметку по её id.
[Notes.GetComments](https://vknet.github.io/vk/notes/getComments/) - Возвращает список комментариев к заметке.
[Notes.RestoreComment](https://vknet.github.io/vk/notes/restoreComment/) - Восстанавливает удалённый комментарий.
Оповещения
[Notifications.Get](https://vknet.github.io/vk/notifications/get/) - Возвращает список оповещений об ответах других пользователей на записи текущего пользователя.
[Notifications.MarkAsViewed](https://vknet.github.io/vk/notifications/markAsViewed/) - Сбрасывает счетчик непросмотренных оповещений об ответах других пользователей на записи текущего пользователя.
Опросы
[Polls.AddVote](https://vknet.github.io/vk/polls/addVote/) - Отдает голос текущего пользователя за выбранный вариант ответа в указанном опросе.
[Polls.Create](https://vknet.github.io/vk/polls/create/) - Позволяет создавать опросы, которые впоследствии можно прикреплять к записям на странице пользователя или сообщества.
[Polls.DeleteVote](https://vknet.github.io/vk/polls/deleteVote/) - Снимает голос текущего пользователя с выбранного варианта ответа в указанном опросе.
[Polls.Edit](https://vknet.github.io/vk/polls/edit/) - Позволяет редактировать созданные опросы.
[Polls.GetById](https://vknet.github.io/vk/polls/getById/) - Возвращает детальную информацию об опросе по его идентификатору.
[Polls.GetVoters](https://vknet.github.io/vk/polls/getVoters/) - Получает список идентификаторов пользователей, которые выбрали определенные варианты ответа в опросе.
Поиск
[Search.GetHints](https://vknet.github.io/vk/search/getHints/) - Метод позволяет получить результаты быстрого поиска по произвольной подстроке.
Административные методы от имени приложения
[Secure.AddAppEvent](https://vknet.github.io/vk/secure/addAppEvent/) - Добавляет информацию о достижениях пользователя в приложении.
[Secure.CheckToken](https://vknet.github.io/vk/secure/checkToken/) - Позволяет проверять валидность пользователя в IFrame, Flash и Standalone-приложениях с помощью передаваемого в приложения параметра access_token.
[Secure.GetAppBalance](https://vknet.github.io/vk/secure/getAppBalance/) - Возвращает платежный баланс (счет) приложения в сотых долях голоса.
[Secure.GetSMSHistory](https://vknet.github.io/vk/secure/getSMSHistory/) - Выводит список SMS-уведомлений, отосланных приложением с помощью метода secure.sendSMSNotification.
[Secure.GetTransactionsHistory](https://vknet.github.io/vk/secure/getTransactionsHistory/) - Выводит историю транзакций по переводу голосов между пользователями и приложением.
[Secure.GetUserLevel](https://vknet.github.io/vk/secure/getUserLevel/) - Возвращает ранее выставленный игровой уровень одного или нескольких пользователей в приложении.
[Secure.GiveEventSticker](https://vknet.github.io/vk/secure/giveEventSticker/) - Выдает пользователю стикер и открывает игровое достижение.
[Secure.SendNotification](https://vknet.github.io/vk/secure/sendNotification/) - Отправляет уведомление пользователю.
[Secure.SendSMSNotification](https://vknet.github.io/vk/secure/sendSMSNotification/) - Отправляет SMS-уведомление на мобильный телефон пользователя.
[Secure.SetCounter](https://vknet.github.io/vk/secure/setCounter/) - Устанавливает счетчик, который выводится пользователю жирным шрифтом в левом меню.
Переменные в приложении
[Storage.Get](https://vknet.github.io/vk/storage/get/) - Возвращает значение переменной, название которой передано в параметре key.
[Storage.GetKeys](https://vknet.github.io/vk/storage/getKeys/) - Возвращает названия всех переменных.
[Storage.Set](https://vknet.github.io/vk/storage/set/) - Сохраняет значение переменной, название которой передано в параметре key.
Формы сбора заявок
[LeadForms.Create](https://vknet.github.io/vk/leadForms/create/) - Создаёт форму сбора заявок.
[LeadForms.Delete](https://vknet.github.io/vk/leadForms/delete/) - Удаляет форму сбора заявок.
[LeadForms.Get](https://vknet.github.io/vk/leadForms/get/) - Возвращает информацию о форме сбора заявок.
[LeadForms.GetLeads](https://vknet.github.io/vk/leadForms/getLeads/) - Возвращает заявки формы.
[LeadForms.GetUploadURL](https://vknet.github.io/vk/leadForms/getUploadURL/) - Возвращает URL для загрузки обложки для формы.
[LeadForms.List](https://vknet.github.io/vk/leadForms/list/) - Возвращает список форм сообщества.
[LeadForms.Update](https://vknet.github.io/vk/leadForms/update/) - Обновляет форму сбора заявок.
Истории
[Stories.BanOwner](https://vknet.github.io/vk/stories/banOwner/) - Позволяет скрыть из ленты новостей истории от выбранных источников.
[Stories.Delete](https://vknet.github.io/vk/stories/delete/) - Удаляет историю.
[Stories.Get](https://vknet.github.io/vk/stories/get/) - Возвращает истории, доступные для текущего пользователя.
[Stories.GetBanned](https://vknet.github.io/vk/stories/getBanned/) - Возвращает список источников историй, скрытых из ленты текущего пользователя.
[Stories.GetById](https://vknet.github.io/vk/stories/getById/) - Возвращает информацию об истории по её идентификатору.
[Stories.GetPhotoUploadServer](https://vknet.github.io/vk/stories/getPhotoUploadServer/) - Позволяет получить адрес для загрузки истории с фотографией.
[Stories.GetReplies](https://vknet.github.io/vk/stories/getReplies/) - Позволяет получить ответы на историю.
[Stories.GetStats](https://vknet.github.io/vk/stories/getStats/) - Возвращает статистику истории.
[Stories.GetVideoUploadServer](https://vknet.github.io/vk/stories/getVideoUploadServer/) - Позволяет получить адрес для загрузки видеозаписи в историю.
[Stories.GetViewers](https://vknet.github.io/vk/stories/getViewers/) - Возвращает список пользователей, просмотревших историю.
[Stories.HideAllReplies](https://vknet.github.io/vk/stories/hideAllReplies/) - Скрывает все ответы автора за последние сутки на истории текущего пользователя.
[Stories.HideReply](https://vknet.github.io/vk/stories/hideReply/) - Скрывает ответ на историю.
[Stories.UnbanOwner](https://vknet.github.io/vk/stories/unbanOwner/) - Позволяет вернуть пользователя или сообщество в список отображаемых историй в ленте.
Виджеты приложений
[AppWidgets.GetAppImageUploadServer](https://vknet.github.io/vk/appWidgets/getAppImageUploadServer/) - Позволяет получить адрес для загрузки фотографии в коллекцию приложения для виджетов приложений сообществ.
[AppWidgets.GetAppImages](https://vknet.github.io/vk/appWidgets/getAppImages/) - Позволяет получить коллекцию изображений, загруженных для приложения, в виджетах приложений сообществ.
[AppWidgets.GetGroupImageUploadServer](https://vknet.github.io/vk/appWidgets/getGroupImageUploadServer/) - Позволяет получить адрес для загрузки фотографии в коллекцию сообщества для виджетов приложений сообществ.
[AppWidgets.GetGroupImages](https://vknet.github.io/vk/appWidgets/getGroupImages/) - Позволяет получить коллекцию изображений, загруженных для приложения, в виджетах приложений сообществ.
[AppWidgets.GetImagesById](https://vknet.github.io/vk/appWidgets/getImagesById/) - Позволяет получить изображение для виджетов приложений сообществ по его идентификатору.
[AppWidgets.SaveAppImage](https://vknet.github.io/vk/appWidgets/saveAppImage/) - Позволяет сохранить изображение в коллекцию приложения для виджетов приложений сообществ после загрузки на сервер.
[AppWidgets.SaveGroupImage](https://vknet.github.io/vk/appWidgets/saveGroupImage/) - Позволяет сохранить изображение в коллекцию сообщества для виджетов приложений сообществ. после загрузки на сервер.
[AppWidgets.Update](https://vknet.github.io/vk/appWidgets/update/) - Позволяет обновить виджет приложения сообщества. Виджет обязательно должен быть уже установлен в сообществе.
Streaming API
[Streaming.GetServerUrl](https://vknet.github.io/vk/streaming/getServerUrl/) - Позволяет получить данные для подключения к Streaming API.
[Streaming.GetSettings](https://vknet.github.io/vk/streaming/getSettings/) - Позволяет получить значение порога для Streaming API.
[Streaming.GetStats](https://vknet.github.io/vk/streaming/getStats/) - Позволяет получить статистику для подготовленных и доставленных событий Streaming API.
[Streaming.SetSettings](https://vknet.github.io/vk/streaming/setSettings/) - Позволяет задать значение порога для Streaming API.
Состояние заказов
[Orders.CancelSubscription](https://vknet.github.io/vk/orders/cancelSubscription/) - Отменяет подписку.
[Orders.ChangeState](https://vknet.github.io/vk/orders/changeState/) - Изменяет состояние заказа.
[Orders.Get](https://vknet.github.io/vk/orders/get/) - Возвращает список заказов.
[Orders.GetAmount](https://vknet.github.io/vk/orders/getAmount/) - Возвращает стоимость голосов в валюте пользователя.
[Orders.GetById](https://vknet.github.io/vk/orders/getById/) - Возвращает информацию об отдельном заказе.
[Orders.GetUserSubscriptionById](https://vknet.github.io/vk/orders/getUserSubscriptionById/) - Получает информацию о подписке по её идентификатору.
[Orders.GetUserSubscriptions](https://vknet.github.io/vk/orders/getUserSubscriptions/) - Получает список активных подписок пользователя.
[Orders.UpdateSubscription](https://vknet.github.io/vk/orders/updateSubscription/) - Обновляет цену подписки для пользователя.
Виджеты
[Widgets.GetComments](https://vknet.github.io/vk/widgets/getComments/) - Получает список комментариев к странице, оставленных через Виджет комментариев.
[Widgets.GetPages](https://vknet.github.io/vk/widgets/getPages/) - Получает список страниц приложения/сайта, на которых установлен Виджет комментариев или «Мне нравится».
Не реализованные методы
Группы
[Groups.setSettings](https://vknet.github.io/vk/groups/setSettings/) - Устанавливает настройки сообщества.
Стена
[Wall.GetComment](https://vknet.github.io/vk/wall/getComment/) - !!Получает информацию о комментарии на стене.
Оповещения
[Notifications.SendMessage](https://vknet.github.io/vk/notifications/sendMessage/) - Отправляет уведомление пользователю приложения VK Apps.
Опросы
[Polls.SavePhoto](https://vknet.github.io/vk/polls/savePhoto/) - Сохраняет фотографию, загруженную в опрос.
[Polls.GetBackgrounds](https://vknet.github.io/vk/polls/getBackgrounds/) - Возвращает варианты фонового изображения для опросов.
[Polls.GetPhotoUploadServer](https://vknet.github.io/vk/polls/getPhotoUploadServer/) - Возвращает адрес сервера для загрузки фоновой фотографии в опрос.
Места
[Places.](https://vknet.github.io/vk/places/nodata/) - Нет данных.
Подкасты
[Podcasts.](https://vknet.github.io/vk/podcasts/nodata/) - Нет данных.
Карусель
[PrettyCards.Create](https://vknet.github.io/vk/prettyCards/create/) - Создаёт карточку карусели.
[PrettyCards.Delete](https://vknet.github.io/vk/prettyCards/delete/) - Удаляет карточку.
[PrettyCards.Edit](https://vknet.github.io/vk/prettyCards/edit/) - Редактирует карточку карусели.
[PrettyCards.Get](https://vknet.github.io/vk/prettyCards/get/) - Возвращает неиспользованные карточки владельца.
[PrettyCards.GetById](https://vknet.github.io/vk/prettyCards/getById/) - Возвращает информацию о карточке.
[PrettyCards.GetUploadURL](https://vknet.github.io/vk/prettyCards/getUploadURL/) - Возвращает URL для загрузки фотографии для карточки.
Истории
[Stories.Search](https://vknet.github.io/vk/stories/search/) - Возвращает результаты поиска по историям.
Streaming API
[Streaming.GetStem](https://vknet.github.io/vk/streaming/getStem/) - Позволяет получить основу слова.