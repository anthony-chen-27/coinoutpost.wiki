```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: test1@gmail.com,
                username: simple
            },
            12: {
                id: 12,
                email: bob@gmail.com,
                username: McDonald
            },
            23: {
                id: 23,
                email: jeff@gmail.com,
                username: chipotle
            },
            34: {
                id: 34,
                email: smith@gmail.com,
                username: smithlikeapples
            },
            45: {
                id: 45,
                email: livelaughlove@gmail.com,
                username: acrossthepond
            }
        },

        coins: {
            0: {
                id: 0,
                name: 'bitcoin',
                shorthand: 'BTC',
                imageUrl: '/img/62.png'
            },
            1: {
                id: 1,
                name: 'litecoin',
                shorthand: 'LTC',
                imageUrl: 'img/68.png'
            }
        }
    },

    prices: {
        current: {
            0: {
                price: 969293,
                volume: 5923,
                24h_change: 3.25,
            },
            1: {
                price: 232,
                volume: 6934923,
                24h_change: -2.93,
            }
        },

        day: {
            0: [['unix timestamp', 'price'], [195857828, 2523]]
            1: [['unix timestamp', 'price'], [195857829, 233]]
        }

        month: {
            0: [['unix timestamp', 'price'], [158276793, 68223]]
            1: [['unix timestamp', 'price'], [195857898, 233]]    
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