* `/`
    * `Home`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/logout`
    * `LogoutComponent`
* `/dashboard`
    * `SidebarComponent`
    * `DashboardComponent`
* `/trade`
    * `SidebarComponent`
    * `CoinIndex` (Conditionally rendered)
        * `CoinIndexItem`
    * `/price/:cryptoName` (Conditionally rendered)
        * `CoinDetailComponent`
* `/portfolio`
    * `SidebarComponent`
    * `PortfolioIndex`
        * `PortfolioIndexItem`
* `/transactions`
    * `SidebarComponent`
    * `TransactionIndex`
        * `TransactionIndexItem`