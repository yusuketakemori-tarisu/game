# ホテル予約ポータル

OutDoc 資料（RoomInventory_CS / Reservation_CS / HotelBooking_Portal）をもとに作った、ブラウザだけで動くホテル予約アプリです。`index.html` を開くだけで使えます。

## 資料との対応

| 資料 | アプリでの実装 |
| --- | --- |
| RoomInventory_CS: `Room`（Id, RoomNumber, RoomTypeId, Floor） | 客室40室（2〜8階）のサンプルデータ |
| RoomInventory_CS: `RoomType`（Id, Name, MaxOccupancy, BasePrice, Description） | シングル／ダブル／ツイン／デラックス／スイート |
| RoomInventory_CS: `BootstrapRooms` / `BootstrapRoomTypes` | 初回起動時の `seed()`（データが空なら投入） |
| Reservation_CS: `Reservation` / `ReservationDetail` | 予約と明細（割当客室・人数） |
| Reservation_CS: `ReservationStatus`（Pending, Confirmed, CheckedIn, Canceled） | 仮予約／確定／チェックイン済／キャンセル |
| Reservation_CS: `Room_SearchAvailable(CheckInDate, CheckOutDate, GuestCount)` | 定員を満たし、期間内に空室がある客室タイプを返す |
| Reservation_CS: `Reservation_Create(RoomTypeId, CheckInDate, CheckOutDate, GuestCount, GuestUserId)` | 入力検証 → 空き部屋を割当 → 予約番号発行。`ReservationId / IsSuccess / ErrorMessage` を返す |
| HotelBooking_Portal: `Login` 画面 | ログインダイアログ（デモ利用者を選択） |
| HotelBooking_Portal: `RoomSearch` 画面（既定画面）、`SearchOnClick` / `ButtonOnClick` | 空室検索画面と「予約する」ボタン |

## 資料にない部分（補ったもの）

- 予約一覧（確定・チェックイン・キャンセル、元に戻す）と客室管理（稼働率、タイプ別・部屋別の状況）を追加
- 料金 = `BasePrice × 泊数`。重複判定は「キャンセル以外の予約で期間が重なるか」
- 作成時のステータスは「確定（Confirmed）」
- Excel（Hotel_Master_Bootstrap.xlsx 等）の中身は資料に無いため、客室・料金・利用者・予約はサンプル
- データはブラウザの localStorage に保存（サーバーや共有DBはなし）

## ER図

![ER図](er.png)

元データは [`er.mmd`](er.mmd)（Mermaid）。実線は資料で外部キーとして定義された関連、点線は型が Integer / Text のままアプリ内で参照として使っている関連です。
