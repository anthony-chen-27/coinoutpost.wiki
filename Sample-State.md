```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: test1@gmail.com,
                username: simple,
                sendTransactions: [1,2,3],
                receiveTransactions: [3,5,8],
                holdings_id: 1
            },
            12: {
                id: 12,
                email: bob@gmail.com,
                username: McDonald,
                sendTransactions: [3,5,8],
                receiveTransactions: [1,2,3],
                holdings_id: 3
            },
            23: {
                id: 23,
                email: jeff@gmail.com,
                username: chipotle,
                sendTransactions: [],
                receiveTransactions: [],
                holdings_id: 2
            },
            34: {
                id: 34,
                email: smith@gmail.com,
                username: smithlikeapples,
                sendTransactions: [],
                receiveTransactions: [],
                holdings_id: 5
            },
        },

        holdings: {
            1: {
                coin_id: {
                    id: coin_id,
                    amount: 2342
                },
                5: {
                    id: 5,
                    amount: 59923
                }
            }

            5: {
                3: {
                    id: 3,
                    amount: 223
                },
                4: {
                    id: 5,
                    amount: 295923
                }
            }
        }

        coins: {
            1: {
                id: 1,
                name: 'bitcoin',
                shorthand: 'BTC',
                imageUrl: '/img/62.png'
            },
            2: {
                id: 2,
                name: 'litecoin',
                shorthand: 'LTC',
                imageUrl: 'img/68.png'
            }
        },

        transactions: {
            1: {
                senderId: 2,
                receiverId: 5,
                coinId: 4,
                amount: 23
            },
            2: {
                senderId: 1,
                receiverID: 2,
                coinId: 2,
                amount: 50
            }
        }
    },

    prices: {
        current: {
            1: {
                price: 969293,
                volume: 5923,
                24h_change: 3.25,
            },
            2: {
                price: 232,
                volume: 6934923,
                24h_change: -2.93,
            }
        },

        day: {
            1: [['unix timestamp', 'price'], [195857828, 2523]]
            2: [['unix timestamp', 'price'], [195857829, 233]]
        }

        month: {
            1: [['unix timestamp', 'price'], [158276793, 68223]]
            2: [['unix timestamp', 'price'], [195857898, 233]]    
        }
    }

    ui: {
        loading: true/false
    },

    errors: {
        login: ["Incorrect email or password. Try again."],
    },

    session: { currentUserId: 2 }
}
```