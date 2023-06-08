```
|
└── Second-Hand
        |── Global
        │   │── Literal
        │   │── Util
        │   └── Extension
        │  
        |── Application
        │   │── AppDelegate
        │   └── SceneDelegate
        │
        |── Resource
        │   │── Info.plist
        │   └── Assets.xcassets
        │
        |── Network
	│
        |── Data
        │   │── DataMapping
        │   └── Repository
        │
        |── Domain
	│   └── UseCase
	│	  │── Home
        │ 	  │     └── Entity
	│	  │── SaleHistory
        │ 	  │     └── Entity
	│	  │── WatchList	
        │ 	  │     └── Entity			
	│         │── Chat
        │         │     └── Entity
        │         └── Account				
        │               └── Entity
        |── Presentation
        │      │
        │      │── Home
        │      │      │── ViewModel
        │      │      │── View
	│      │      └── ViewController
        │      │── SaleHistory
        │      │      │── ViewModel
        │      │      │── View
	│      │      └── ViewController
        │      │── WatchList
        │      │      │── ViewModel
        │      │      │── View
	│      │      └── ViewController
        │      │── Chat
        │      │      │── ViewModel
        │      │      │── View
	│      │      └── ViewController
        │      └── Account
	│	      │── ViewModel
	│	      │── View
	│	      └── ViewController
        └── UI
             │── Launch
             │      └── View
	     │── Home
             │      │── View
	     │	    └── ViewController
	     │── SaleHistory
             │      │── View
	     │	    └── ViewController
	     │── WatchList
             │      │── View
	     │	    └── ViewController
	     │── Chat
             │      │── View
	     │	    └── ViewController
	     └── Account
                    │── View
		    └── ViewController
```
- [JK iOS Butterfly Architecture](https://medium.com/@jungkim/%EB%B2%84%ED%84%B0%ED%94%8C%EB%9D%BC%EC%9D%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EB%A5%BC-%EC%86%8C%EA%B0%9C%ED%95%A9%EB%8B%88%EB%8B%A4-9d4abd71c3c1)를 기반으로 레이어를 나누어 폴더 구조를 세팅하였습니다.