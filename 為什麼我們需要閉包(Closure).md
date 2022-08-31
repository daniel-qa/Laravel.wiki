* 什麼時候開發者需要寫到閉包？
如果你希望「別人要依據你規範好的方法操作狀態」，你需要閉包：
閉包的用處在於，「狀態管理」以及「強制它人依據規範操作狀態，而不能直接更改狀態」，因此假設你有類似的需求，閉包是個好工具。

- 簡單範例
```
const createButton = () => {
  let status = false
  return {
    getState(){ // 要透過getState才能看得到status的值
      console.log(status)
    },
    clickButton(){ // 要透過clickButton才能修改status的值
      status = !status
    },
  }
}
const ButtonA = createButton() // 創建一個按鈕的物件
ButtonA.clickButton()
```
這時候，閉包「內層的變數不會被釋放，可以被重複使用，但又不會被外面讀取」的特性就會發會作用，因此，在這個寫法中

- 一定要透過 getState 才能獲取 status
- 一定要透過 clickButton 才能更改 status

因此，你不能用操作物件的方式直接更改
```
ButtonA.status = true
```
就必須用規定的函式更改
```
ButtonA.clickButton()
```
這時候，我們就有一個健康的按鈕系統了！

