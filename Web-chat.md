Web chat
* [Milestone Web: Messaging](https://github.com/domits1/Domits/milestone/16)
* [Presentation Messaging](https://docs.google.com/presentation/d/1sK-o0pB0bkBA0qR2RcO6sPkPUsW7pdcKT-_FwWyqgX0/)
* Messaging system ([AWS messaging](https://aws.amazon.com/messaging/), [SQS](https://aws.amazon.com/sqs/), [SNS](https://aws.amazon.com/sns/), [SES](https://aws.amazon.com/ses/))

The Chat component is a React functional component that serves as a chat interface. It includes features such as real-time message updates, user-specific chat histories, unread message notifications, and image uploads. The component uses AWS Amplify for backend operations, including GraphQL queries and subscriptions for data fetching and real-time updates.

## Key Imports

  *   React and Hooks: The core of the component, using useState, useEffect, and useRef.
  *   AWS Amplify: Provides the API, graphqlOperation, and Auth modules for interacting with backend services.
  *   AWS Amplify UI: For authentication.
  *   GraphQL Operations: Queries, mutations, and subscriptions for interacting with the GraphQL API.
  *   React Router: For navigation and handling URL parameters.

## Class Diagram

![class diagram web chat drawio](https://github.com/user-attachments/assets/953d3dd1-4539-40c2-99fb-bcfcb5cf13de)
[Class diagram edit link](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=class%20diagram%20web%20chat.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22GRiWEWmqxBbGfWWARzwO%22%3E7V3Zctratv2aVOXcqqTUYnjEiDjKtsDYsB38ckoWiixaHxqD9PV3jCUJAxIxjg04tlLZO6hZ3ZxjtqvRJ7UyWJyN7fs7a9Rx%2B58UqbP4pBqfFEUulor4h3eC%2BI7ES97xxn4nvvd448oP3eTF%2BO7M77iTtReno1F%2F6t%2Bv33RGw6HrTNfu2ePxaL7%2B2q9Rf73Ve9tzUzeuHLufvnvtd6Z30d2icvJ4%2F7vre3dJy3KhFD0Z2MnL8Ugmd3ZnNF%2B5pVY%2FqZXxaDSNfg0WFbdP6iV0icp92%2FJ02bGxO5zuUkB%2FGA9HM985n56FvUVj4E3t2RdZj6p5sPuzeMSg5NR2puf%2BZPq1O1nEnZ8GCUUmc3%2FQt4e4Ov2FV6%2FiJxKunTu%2F3zm3g9GMPZqgml5ydXo3Gvshq%2B7jkYwbeDyexgxXCmtvXLFkXOfYneCdi2SY8sYty16svXhuT6ZJb0b9vn0%2F8W9F%2F1hwYI89f3g6mk5Hg%2Fglu%2B97Q%2Fx2UJc7TsYU9UrWcJ0mc0z5B3c8dRcrt2Kyn7mjgTsdB3glfloqxBCIhUCLL%2BePgFreu1sFU7EQAzkGsbes%2BpHP%2BBGz%2BjlsP0mx%2FZOCoUqViPlor4yr8nhsBykAYNRTwb%2FxqOdWRv0RyGYMRxEi%2FH5%2F49bk3nb8oXfu%2FuKwtMc7l%2FFIeWsEav7qC%2FG48zsdd0iGjqb21L5dout%2B5A%2BnghL6Kf6CYBXpq%2F5JR58quJYfr%2FGXr4%2BnGA66afuCdS6gMXcJjzUmg3Gn8zt%2F6l6hW7wzhyojHKeDBKppDPxemJ5GRowEpbAbElRpX0AobgHCfGK5k4lQjjkSDoAE%2FdhIULYhYbCKA9AQ%2FMqBsD8gFI8OhLRLEAFhNnG%2FuVPnLrERn3FjbHb%2BEyHj12zoTP3RMMfG%2FrAB7%2FLY4ChkgGOD4X0%2FYqRgeOI0yxkc6tiTO7cTX%2FTtW7d%2FMZr4AkSqMY5Gs3TQ%2BgIQpySWD%2Fe8HN8egP39Fdw0R%2FdxhetAKqQQ8RTT98dFbUcuynvj4jb3784egpqxgFf6vtP7PHYd%2F94HDSjpuWzvDxVH9wDk0rZY0Jy6A8SCeSj44lBQVjdiQTkjGJQLGWwv7SsWTPITKWUQMz8y7%2FXbLtMruQLYVQGUdobG9lgwEwj7s%2B1p%2Bf%2Fotv3ZTMxQ4plM3J9pV7ZIM4baccefY289K7GXy%2FKrwaBwdFlWU%2Bx1O56bWGiQ8G7kjYZ2v%2Fp4F4yZASOJ0D6%2Bcz4SgkeKdd3pNIgpbM%2Bmo3V6ugt%2F%2BpPFwa7oqh1Xxt%2FGYvUiSC6GnTLz9Ljs%2BPZgNOw07%2Fxh9OCb39%2FOqtj2TkazsePuwD34GJ77WzbHGRAS6rdMHrt9e%2Bo%2FrM8QZLEwLnpBgK%2F4AIokfZVW%2FujrHoEsfS2t%2FCmW1huIxhHXuZrvTzUjr7saSnEDbRHpUjXFub7la7F8bh%2BPpm%2F4NOszEfgRVfkI5yUxX4BwLaXoLoWKS7upuWL7E09VkU7WuJrgcFWnKYfUaar%2B9%2Bg0jHelEC%2FbSX28eCwmrg6mC9VkCvVJXajvRRc%2BW7VIxXXVokobk5zPLLAfXZSQdUUXVe7s6cQZu%2B4wn0TdyyTqMpB%2BKl%2BiaPuKnNVtvnY8dZbPov6Jt63uDo23MotaSMt%2FBIShO1%2BbRr3Kp8%2F2jIWjZ1EL6hYs5DPqh0XC0SdS1W1ISCZSEzPxOZ9CPRgqjj%2BFqm5baAFYXMHRj1GRg%2BKAoNh1RnZ%2FoMiakf3Qufc%2F4OLJsefVC%2BmcVCTadqdTW7qCn9dWVEUTa7GwP4xQfy7o%2B4PI8Z2CbRCJll5kGID78WjgT9wcFnsMII%2FvFKTXVbUmbp7Kfp1U9mZScDkTssLvg7JbL6U4%2B2ZT2TulpJcZ7%2BXFsurf5Lu38vbJRHbCrScT2Yky2PuknlwqrU%2FbrSFOxdMTWVOKevT%2F4nr9W%2Bb0Xis%2FnVBrIz%2Fduu%2BP7E55OrWduwFYkC%2Fx2ssSL03aNVMt7ytTrW1LUEKEkzS1nSeknuNlLGXq70lTa9vmK2ZCEbTG%2FXyTx2GgcPQstbZtBTgVQg6EgwHh6PGoti0b%2BUkp2AOSYXg74T%2BzidtK1ESemzwcQo6fsNbyPT8v5%2BLR9%2Fxo22ajosRTubMSCHxeS0eu64Fc1veIkuP7BVl7AFZQsoTI5LMIHfIc5cGwcXxXIb0xOM9Rvt5y29LG%2BjYlnTU4bI4ynTRy7uxpPDuR54r2kisqZKxqzN5ApOwrV6RvyxWtTVuO8v2Az1L4%2BrMV%2FtH3A%2Brb0kX20gvIsXAYLOy6rXB%2FWMhjwBczMcOBO%2BzeUH1b0i%2FfG3pAWS4dXZaLKfYecvL508rU83Ii%2Bol9VOuzyo%2Bbqo61jyoxjU9PP8dZl9ebfn7ZArW0T59vmnzdTZMbc7%2BFYlraD7prspC23Nfu7dXI6bkkHNmcx3KvwfvCBusVPR3KHfiYz0La4H%2F5lG9Pe5HBX8rT3zPvf5J1ws%2BHdt6fz8RdM%2FN7c96LWZn5Qp%2BD7vgP%2BOlF49%2BcraF%2Fv1T4F%2BPRgw9zj3ufK6PBPYR3OP1PulDquh9V%2Fm2tqVxl7AttGefHHHgX47ZlAfE560tErR8Cmu9f2C8uMmLHA%2BNi2%2Fxgx59sQiOHxCEgIR%2Ffvdg2YTBZ2cwySG%2BDX19kkGHJxK3b8ead3AwdDFtHX49wkp6DSKKXPGp9pYzFWtQqZ0xALhewry1W31vUevKbffNwNfKlqX8i%2FEtBeknYmgmE%2Fcn%2Btq2SE7cPP8PtxOdU55A4FCQyzMGBIbHt2wQbkKjZAzcHxWFAkTGteWBQ5HPTL2Zi1irzTC7uL7%2BVlaTc8k0CZ6n4ITXLg8op9Hke4iAynxV0Hlboi9uCzjW48CN2SQQ6oUce%2Fc5RchiUHN1fKObH6ryci7sa%2BP2ZhnQSYO1rhY%2BfqpRgGh5nNXLJ3hsmMhLRB5bsbRMUmwfv5pA4ULrg%2BC5BVt5oL9OhOYr2hqKjuwzJNpz3uzoyzbxdlz0ms8JPLntMvPM3suyxJL93nu59xauyK%2BuTNWdvhfVphz9n%2FfNYnxxz%2FzTrS2%2BL9Wl%2F4BqWLF%2Fq%2FCoTh8VkHvg332M4OajhTk8X5ezeG7uVY7Nb0Y67jeVPPgf0TM1OLn%2BzB36fN767%2FQeXuaQM9vM6QW3H%2FWXP%2BkuQrKyASK1yeIE3kHx960mboCTW440YBSU54eItwEbOYbOVTW9r49Sy57%2FLJE%2Fu7Hv%2B9Adipdsy%2BXu%2BkSu%2BjRf5REnkU9vpeQJgaV5spo%2BnhNupPbnnfmvV%2BOUvCMpT0WA5uSsQ0fGF6alMJpczccSj8fX%2FkjfZBCzTJ7UcXSrfJg%2FeJ%2BV0AbgqlYvvNeUmONVurxczJ7zXbs%2F6MzuUfPv7peQYo4dztaN2Al21Av3BGTgPVrOn169K0XuB6bln8uR2aJXMwZ3U%2BV4unAcllHBmndCa3ao%2FhuehObeM8oOj3gxN%2F3TuDP4Nb37%2BUG5a30Ln7N9u59uPu85Z%2F%2BHi6ofWvO73rlvy%2FU3F9DqDfr8j%2FXhwDcm3KuW5aZhyzS8HtWbbN8%2Fu%2BvZ1Z9Ths25LQb2qfX0p2cl1VyuiTun2rIVxNv7tNM3qpX47%2BDa9lS4rF5WSZP%2B8nNw0teLN2b8DJ9SKHM3N9bfgUv1xd3PW798OG5593cCoqr75vRdcXJnzH1cYrWGWzG51blVavL%2FA%2FQVG10cPNKvJnrb8i%2B4i7JyV5uZZaXAzrPVFL8X7NelWLU%2FbSmlyq6Ie3woum6baaDX8c%2FTBUS8fnMrpw83gBhRqrLSTKidb3c7ZZa8typ0ri%2Fvbwb93Tq8TtK8v72%2BudemiO39IxnbDugegdOV0dHPdH9rfWTepCSor%2FV7nzFte3wz6k1v0t%2FPzx%2BSfSu3unyvzAeOZt39ejsyzm%2Fvbsznar6HtG9G%2BeYa6etKi1m3Pal1HtoyGdm5U1dqVhj6WNcswvUZYlXGt15uWVOuaE6vpSedd3Ov25vVKeWEBKbWmF9aNXoCyWr2iqSirW6HjWc1qgHcly3BSzxphb37ebes1w5LqhqhXO%2B86gWX0wlpQVvBuUAu9sBY6CsvWKtqi1rRUK2x4taaDNoHkZm9RC%2BaLWtjCNfrdNTWzOpdrgSbXxfOqirK65Wu61SxLNcPzmkZLRbtzK8T9poN20e9uDzhoSPXKqSHq7pZDK6ob%2FalyfBh7Y2Eajo532W5UtltdnIP2lqA%2FaNE0Z1azMa%2BF5sazUwP3JV6jLlXU26zOgPZAIN6oKjVfU6ywp6GPKFtG2ZZeC62Q9W7wJxpPtydhfBhPVBY0mIuyTUc%2BZ72GN7f8U9usLvmrWV1RXkJ5qRZWg1pwauH98LxbVsEDKXlmhe0Q%2FWTd0BwaxuMFtQrobJizmuEsrC75t%2FmsPQMWVPRRNVnuSuP7QU3wtkG6SaCtJMYaaOCrqaAuPGuhfRNjwbOqBV5WZ%2FVmA3RpLNAf8hI4gCwJPK31VUEboGN7IWgEHAJnHCPqbIPW1DZlYIm0Xy8HLIFWDYHfuBxpm5QjdqT6VeYz1AHer9ANbUhpjK3Tpg5cgFdsU4vGuNJXyJmgjeHJFtsk3rqOXjc8jN8EBjXiY4H68aysWj6xA4wCU3Xyo%2Bug%2FpYWYYr3y6gH9I3kA%2Fg3MU7Ir2EKuasJ3JX1ms9%2BsR8m5SpEv2RBT6OniPGg%2F5bRUoD7qIyfjMMDLnuyabSI70R%2BIJe9oHZ1aiXvohzqBv%2BaVTmpO6E92sDzZV8UgZ%2BuNaNcoZwS1z2vRbwMKXOoC7SkfLJMVYn5v6jzvsG6IHthS0Z%2FNFEfaAHZQp97IepTKON1w4LcWEvMcez1K9bJstBhSVmjh7LQdxhT3JdQjMlo4T1Thawt%2B2iFAt%2BgQUsC%2F0HXmAbJuMijZmNBuj7SuJ3IGvSDJz3SUtSDfnoqsJnQLHrPaLP%2F1F%2Fxu9WQbUI%2FAmsxXdBHq0l9bGkc%2BzodxftB3XDCjPvk7by%2BTt%2BFRX0NGYKuTOirCR2FcaE%2FM%2BAb%2FzpqTF%2FgrxXTt4xxOJCNNsaQoq9OOwD%2BQx56%2Bgp9dWBDQxm2Ia3Sl7hDO%2BhHK6TsrdCXcjcXenINw6QvcVlW8FsGHxMMR%2B9Dj8NWJLyN66ddbiv1RwwrlIG6UUYfytIjhttC7iEbeOatYli8D9sBWXOCVRoT23ifOlLYgqhMG%2FSeSzXKGXCGdsAXD31uB7iW69SNoTerVTbsirhHnWZCb3jAuQd6zkPQlLpVIg0t2oLQmVCXsJ%2BwrSHrAW1xDfk12hhHA3aiDf5awK2wIzL6D52MOrqtCfsImkL%2BWwJfaB%2FjrtIuqPUr0W%2FoaNAdNgXtBvVIrqHHe2i3AWw0ICcNyQrW%2B7%2F%2BDLQIe7PIVmPc%2Fpz9V8Ef%2FNcgTtdsNeQI9gf9DGEbIR%2FUjeDbIrLzgi%2B6oAdsVyPcKAu7ApqE5DF0JMag6ZG%2BMUEL6Nou%2BmN48AOtDb9l%2FRns3iLSjQ7q7U3q1NcGbW85oM2g%2FNWNlhz1KVUvbAjsZwgs%2BHMNeJKELjRMFX4LyjaoX8F%2Fyp%2BH%2FtP2tCA3wg9bCN2JshwP8EH509B%2FOWnXot5oVrW4rFYHn2EHNsez9mzTD9uod8MP86g3A%2BqpyJbQ3sxV9At4hWwKGy78L7zbw9h7CtoB7hopvwv9xFjbaAc2okKZW%2FO7YjmFjm%2FCn4DsCV6HrZjXPWDXom6aC%2FvUJc4b5D3kV%2BiXQNje0IKeFvYDego6MaS%2BK2O8sBnNhlIT%2BKN%2BruIZ7KjQa%2FAlgXPwBTJMWvUk4FyOfMUy%2FBiLfQprpDntgaCFqcf6ErztzemjQp7mkT7D%2FW6PehY6sgGfuhFSJwo6g%2B%2FQmYEVkPdsF2Xh45rkE3Qw7Dr85dYk4p%2FwNWBfoNN82HfyGjQ%2FZzu0DyH72CLu6WsF9AnwnH2GnoCMU6%2F4mzIT6Xj4NPAfPW%2BDB7EtaVPGgyUPHsuiPtAZ7YNW3oYcgw7kb5k4kjb8l%2FVn8Ic4dtCIfh7tDugDX8rwFPhHxC76T38Q713FZaEroXvpFwWUIegz8Iu%2BrxX5zQZ8dcpTl%2B%2BC980y%2BwtfkH5zG7q2JeQpikfYfpVlNcoIbJUW6SzwA%2F5CvRn1SWBK0MLbjGvWnqXjGtYLvx%2B4gU3fjGtC6ty68IfaiTyh3y3qbYypnchN7BsAd8BiPS0vsW9uUUa0tLxgXFe0C4g9yKt1eUFZjzoZdAGfU%2FLSmpOmwDhoatGvBQ5Rf1gOhH%2FuA%2BMhMA3fRNhRjBPXsqi3W6YuAU2r4SYG1p5VE6w1UBf1F%2BRe4LIhU282DaFzZWIetow%2BoUpbxNiKtNjgB%2BML4ASxh7ADQg%2FRD4zj19WyZTWq1wQ%2FypFPKWITRxb%2BaZd%2BC7DWhG8exD6lYUG2Il8ONkRD3ALd58mkRV3YXg%2B%2Bc0rORKwCfUQbkXom9Hq3NY%2Fi4s34lLrAwXPYz8qm3YLeoi4IWZeZirdXnwHvtK2gCWKFkPXS12A8zdgliTGB9zgHgLKkNfuMetsKfQXGOvVK4ts3qJuo7zfj02g8zZbQR%2Bn4VMRRC%2FrX1INx3bQTcd0iLoa%2BakRxcUWj%2FlFqQkZbwucBP7QoLqYeob%2FckuJYkfoTuBZ2mhgC70TWiWVBV%2FoGDYXyDWzMqG%2Fg3%2Bgx74hr6PIWxkt%2FFr4t%2BkWdAzs5E7mHpif0Cv0QxMj050S7wm8CbinDIl%2FiU6bR567oM%2FmHvrYoA6Idy4C%2F2KRNoI8IG4g%2BitgPMiFiGPrTrLci8hiIoZxoPIHQt9RR1AeaqBeyFpVdj%2FEh74xTqFOX%2FGP8W9%2BI4x%2F5A14L%2Fgg9g7HCJ%2Fk28prNKv1y%2BLqwg036yu1INxHnVyIOVqJ8EPQffXjabfji1GlRrEtd1oPesWi3FcbXsFUacxf0F86ZJ4P%2Fj37pIu8UmsCnpZtRDC0zloBNRbvw%2FdAGfc6oXhFTg%2FeNCeNY2B%2FGvIEZY1fwPYoPwIsWY3M1rhNlykpUJ33CKuPfRaRHmNsqa8w%2F1K7mxJ4kfJBuVRN8J91CD35sGfJOHMO3o72LciUB%2B1s3RGwQx0CMt1CfqJv5HxFLqJGfQb8Dtga%2BoRgPfQnoIfgF5P08jg1FjIGy8Hd6kf6mDTTo68GeQa8Jn99nux5ljO1Cf3vQUZYa552o70BT%2BA%2BiXdIRfgjsiChLfde1GEOxLGMCxi9ajTJiUN8BQ11Hiv0MYBrxWTxeoe8gq%2FVIJ4f0byAbajTeXkLLhbWJC4ErxHaByJlQN4MXHL%2FDOJ95K5Q3IztEvUHMhvRLTeYjBP8txlSQ5xr7DL7WhZ5A3NCl%2FJrEMLDDPrMsZZ3%2BGmM%2B4TMI%2FWuJ%2FJOjCf1KnAl6mZBJ6nzmNzPKEhP0tYxeXBa%2BvlHVRS60SR%2BoTezpcZ%2Boe5S6iNfox0DWYY%2BETuF4mtSDPcZP9EXYRmgJ2WYOjzIjYhXUiz40WyF9SZGfhV6oMfaP5Desczxdjzon9veAE8R8UZ5K%2BE%2B0Jwvhe8HWg7%2FocyRHlsiTCN9L%2BJLkaU3E%2BSJegbyC5tBTEXY82kM10ilVET%2BKHKzAJOqBDw15UZc%2BHeU%2B8p%2BIHUnELoI%2FLFuW2Cfh7xD7IhZtxM%2Bo%2F6243gb5HNIXbMY%2BHPOKsBcT6mWMGZiBzhC2hL4WsB3Ct7yaRzo9tCBDLdKYdJKpF0gn6n%2FmmkELNcq7lYVfaTEGN2hnmKf2xFibUe4asmrNGfOtl2W7Hnxu%2BqsmYwi2O4f80c5SPnVLxAEOdYUoC7vA3IjCdoUOoi8GfY92dSFD7EcobFiSr4DMISaP7AP5rJlRzhF6n3qZOQbW06a8yLWk3lDIE3WV8B0he6CFKcYj%2BgQfjrEJ7hPjwFRDYg4vyT9DriGLcw10U0UuEP4YeBtQd2HszDusPzPMeZRbrYaRTJfZJ%2FgYGPsV2qLuYewU9rQoPmSemX4UaNgtC0xgHHoc%2F2nM3VDG4nqBtbZMXUNbIPK%2BsMGw5QH1IfOrnN2KYsMyZZDyhLH%2BVs8wP66IOKaJ8UZ2V4%2FmGhxV5MNoV0VM5%2BjEI%2B2fyJ2HjThOa4h5hsgv7WkCB9DX9chXC2jboF8D5mFpz1EP9Cl9Wm%2FOOBx2SPgYYkxog%2F4M%2Feya8BPoN%2FTiHCv0O%2FhSYwxxRb%2BmxfHz2Zzyzj7Ad8fYGwshv81GPKfSBt9xj3lJ%2BrPUV%2FBno%2Fwv6dhSGftd%2B6c1xnAW4%2FuwHec7iQv4I5B52D8t8snhXwm%2Fhvkg%2BKmQb5FDDZnXge1rtvU4ZwmswWeFrcAYZsxpCV%2BBz4R8OMwj4BnjLMqDF%2BkY6MW6wBNjH%2BKWcyY9LfLh2KbFd6Nc8AZvaEMhd3Pq2IQ3KBvzhv4ScQE%2FO9jkTVUijqljQXO0y3kekzGnEud3deZiaqw7yMIM%2BcMYiTqYPu86H%2BrCjjoS%2FWeR%2FxP08LQ4p8KcAvCGeAR4jekI%2FpKOlBFT59wac7%2FQT%2FQ%2F%2BGwRtUlf2GRMnOozeAxaiJzpQtCKeQ7m%2Fpoiz6Ezf1cXsmiBVvQPBRZJn0hGgGHQd8GY9YmxrvGIMSB%2BA3Nt6mTb9IuflNOLSmnIWU3OI194nIHn39dY66RvHsqvpdc6FTPWOhX3ttYpWUW1svrAc4fu2O5%2FiQ7W8Yfel%2FvxqDMT3%2BP6snrCJ89kwr0DHpaSsYjuKOenvPrZrmuo0JOzfVdQoWaf563tDRfpXbDOkuPcHv2ypY9PbGaMVqO8xfWRr7N95VHsXnJoSiYm9vb1juV6uzQk3E75xR9pyBHxXEQkR4UfERHpdfDxSUo5GA4MhpP0aeCHBkPWOsboXL173Oa6wC%2F3gy%2BTvh%2Bv5Cz8bzbiU%2FSS%2B%2FCkeDP68n5yDh%2F33X45udVs%2B%2BFh0hl7%2F3vojTrdwaTgBSC09qXjPrj9Edv4vDyF4fFAv%2Futx%2FnlXsqLvJRCKe27qpkfH9%2FbeW6Kmj61iQdvSJ%2BTcyBfeYPth9dL2s6o%2BY3bkgmS%2FWEkfVIHNAr8ln5upw6Phyyn5bB40NKRzdh1%2FHsfY80RcXhEZHkuB0ZE2nPJ3djjgGGZ0TgiGtIZMcH2HAuHxoK6q4O5PyykA1yw1m2N%2By%2Fe%2FJvj4dl4yDjB5dC%2BZPpA0P%2F%2Bdxrcu0MeC5sj4tCISM5vO6KGSCdF%2Fcmla%2Be%2Bw%2BFDTenonqSa%2FoiJM3btPEF%2BHECoR3cm1fRhgrP7Tg6IYyWjju1RqoqeYnt%2BSMShDonQYuI%2FfUiE%2FrYOiVATQOaweduweVvnlKlJBP0XwWYFKe01oLxj2CTfz3ozsDnuqZZ%2FBJuPp21UWXtjsFFy2PwFsJHemG%2BTrCL6m2DzAY3UydsyUsue%2FyXnpiXno91Np%2FcT8ZWYb%2Fhrf7396nSGXx2EyqO%2B%2B9WeTyaIu30HdwZ8jv8eQMJvp9ZN4%2BrEum6f%2FGu2vp1c%2FKw2%2F1Fb59%2FNnzeNRr11%2BdNQy%2F9ohX%2BMk1a1cG1dnreu2ISPivFPSdN%2Fqb8cTSvpctE%2BUW9Lv3BDKRaKnVutUHC%2BlJRCqSD%2FKsm30gmiZM3RlNuTX2rJcRXX%2FiU7X3mO26ssIyptLIGXpZN0UH7YNfB61geiXmPl2peKSP49LpqP16fly9M2lqetp7wepS31ndKtX715oYp9BWDr6iawk2zwU9%2B4lbX9QXvbx6z8qTuIvlVlj8d2kEJfnosUwDy85X5CRb1k4V0m%2BPaX%2B06WeqWwh%2BHag8gGSqPbLm1kDr93Br%2BMdX6Hht8O%2FuHH%2BkLbH7AxY3FetgnbnwVLL8G5aDVzhfHeFEZxR6TtUWGkF%2FecVXOkvTukyXJ6WcChoZb19dDXjDhn9%2F2R3WmN%2B3mo%2BRFCTSVjqWy2nU6%2BWrUHTGd9NzPrI4lcQdsMmJcrCxhyp1a%2BUesv07onO2P27cSj6cV5j4CsLqbucCL8%2BRyVHweVxw9TC1nflk1Q%2BW3U50dkfwvJHKLvG6K7huB7hGjWzv4Eov%2B4wTo%2Bc%2Fy9L%2Fxlbck7NACzUnl5JvmD4G%2FX2GaP%2BMuaIP7gqeTn8zFj%2B96Bc8mFrNnQrBA12rRzwWSDN3Q7YND0c6Rr%2FrOubHJn7IMpo8LRw9hCOk39SrlDblv8Ei9RmXz3J9MR%2B5vnD99d%2FvDkZCN%2FqO2cndH3duJkISsnTmUcn8WRB8HvRu8uVdhflD0sZKW3Cc%2FVw4N%2Bi1Epv7X9Vi6w70tg30BidVu6f0KHIPZy1pZA5ph835g8fib1JCuREBsR139wO5m4zHH4vnD4BjKqJ9vWhdvAz509zRXjhwLk8VOsJ3mK%2FwPjb9fU8B7xp2Tg72On%2BP%2BAjxnnsR04xX%2BStZwiK8X%2Fv5k7Dj4%2Fkc7PFc07UzSlHQG6P0VTyvK8ckXzzHSgfPR9KaV0KHdRv8q3C7w7naEox08b7G3KryUOI%2FxSISmd6aULqzgBIPJJv0%2FvbtJPlhKV9exZv%2BWs9x6gvW3WD4yezib5rN%2F7Ub0nf%2BGs38m2Wb%2FNyb4ceu8LesefvzrZNn%2BF4U7czumoE%2BTB60eC5PGnr4rbpq%2BykrQ5HN83HN%2FALFYxK9n3sXMpf8DHnfcO7y2XUkxvMMpzKe9SZ2R87%2F7Q%2BdesiZ5XyaUYbt9dPeyvsvxeep5PeYf5lJK0nk4pyrvq0f1lU0rbNhM7SyzmK6nfkwpearO%2FKKdS2radOI8iPh4cj59nKf1m5VGeZ%2FmAkDx%2BnqWUNd%2BXa8iPCcc3kGcpZU3Sfew8yx%2Fw8fh5llLWbJbW8SdxeJArj3enPN5AwiVrHmsvX1fIEy7vOuEiL896XR7kqu%2BqUvd27KWaZIHylMtHUcKlnYH7VlIuqrRtu9cuZyvkcHxfcDx6ykWVsuZgVnSm%2BDp2jskPhMmj51yWX0XMcy45HN9AzkWVsmZJPnjO5fl8PHrORZWyphe0POHyXjXH0RMuqpSePci%2FmPQeoXb0syhVKfObH692FmVlNYWSp%2FQ%2Bvf%2BU3vLrwE8abH1vFlveltHLkyV%2FuZJ91Fd%2FUe5O3pYsyQPTjwfH4%2Bfu5HzPxcvZePTPqqrytkWYmefi5GrkfamRo39sVZWzlrjlauSZEeCuXzLdox5Jp7fyrVvvUWXIyv5S4rgcjxj%2FL5%2BdgXJ31qjj8o3%2FBw%3D%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

## Sequence Diagram

![Sequence diagram Web messaging drawio (1)](https://github.com/user-attachments/assets/e99aadaf-2086-4980-b511-857f6d40ab60)

[Sequence diagram edit link](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sequence%20diagram%20Web%20messaging.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22YVmFtqAlZWMOuMCPK-ok%22%3E7V1Zc6M4EP41rpp5SAoQ4nhMPOfWzM7UpGrzLINiUwPIC3KO%2FfUrmcPo8EUCGHteHCygwV%2Bruz%2B1WsoETJPnzxlaLr6TEMcTywifJ%2BDDxLKA6RjsD295KVpMC3hFyzyLwrJt03AX%2FYfLxvLG%2BSoKcS5cSAmJabQUGwOSpjigQhvKMvIkXvZAYvGpSzTHSsNdgGK19T4K6aJo9Sx30%2F4FR%2FNF9WTT8YszCaouLn9JvkAheWo0gY8TMM0IocVR8jzFMUevwqW479OWs%2FWLZTilh9wA0vyv2%2FsfH81fn3IPBMk%2Fz9%2FtK%2BgUYh5RvCp%2Fcfm29KWCICOrNMRcijEBt0%2BLiOK7JQr42Semdda2oEnMvpnssBSHM4qft76oWf981nEwSTDNXtgl5Q0WLN%2FhpQK7RPBpowDHL7vRogE%2BqDoNKpU%2Br2VvcGEHJTRHwGSB04OpMq3KshwVJVgh10Sp7pBvjpKpgPR5hXOqIMUsYckPV0l8E1CSMTw4EhGzum9ohuOfJI9oRFJ2yYxQSpLGBTdxNOcnKJEQJSsaRyme1n7AeBuYTQlnTWcEGpSdzrqiAvIXwjE2GI6WcQaAX7mnBbhq%2Bvd4lpPgN1aB7tsHuEDECqpYeRqsQFdYHRBNcBre8LjMvqUkZY23IcoXa8xMER8RzJxm5Hcdg60aPxwqAXwvek0XqYGnastwjGj0KIrXYVY%2B4SeJUtrwHC4UPbRhSLjnZJUFuLytGbr3SZIDHUXZHFNF0FqH9e9ur1b3j1o3ygCOfe1DyzctxzIB9E1RNXJ0PVTHwIHXxrBq9k5RzezxawR3dU9vyP4AoUTETNiyC6iS%2BtW%2Ff5T%2BgxjleRTs0vqpm7Lp2SLgdlvjhXsEday5qqM0VHdLyO%2Bcv0EQkISEaM3vZHUy5kFFBaKS7gVMQzjT8MAkCkN%2Bu5bd6NT%2FOvbtbzGJRgcxdT2kM4pjqgT8lVYieNBTNxkAxBhV88ujOY23R1DXJqPy%2Bm8omYVI0WbfpB4A0ZkMTepNW%2BtconQ%2BWefdHqIsKd0LewUHJRyS4rP%2Bms7y8nvMHU4YPbLDOT9k40eKAt4x8gXP1lnGasnfKC2El%2BfiiA9ri5vZj2jcP0KfJrF5y9b4tH41DC8t8gNf0oFMtQ7mbLI%2F7JmzmeqQ%2BwOiaIZyPLgjg6YYvAd3ZOo4dpphRHEu%2BJoZpk8Yc%2F9TZtMMlIbss8izjc3bAJlBuYMzqA7HmQ9RHE9JzFOcTAx48AIcBPX4s3Fm5kEbjjMBIccP0DatxBDYLahr36UbcBYx%2FoGsX3TTI5x%2FV3yi7DYoVHjDYZzP3rEXZs82TMMqDoz3Bcsor65IwruvD9ywa9aSr4IAY9Zt3jdIRfHMsbIKeZoCaMxcNx3UmZlXD3uFdjdq3aldHPNgdyZ6lNw10Ax4nV7VqM7q7fLW58ANpTQckKeWDh7iyrqUBXXsXytNNVT3NxGoTsSZT4JClSuevJ1YUrIcaOYJe3Z46ijqJmZQpUVn3M7GzVOpF%2FA1cHVWLWCd5KzSAdMNnjukd3JlPbZOWiuSeqZ%2FQEcQzjqyXNki4nbbmSJ3n6CuVaeSgh9LnK6jCc5zNF8PqSmajS%2BuiFHFHny%2BAahB%2FMytROncfksrgd4eQV1biZo4v2HKma%2FthC4YJTBWOevy7IUmdQVrRNKv4QjNRqrasjX0ot%2BkNri4pLYcXiCwr6ty6%2BNntPfL6tp81NT2HY6ZieQbiynGMaMxljoRPnRUsY8b1Z95SVddBl%2Fqx28bca4gvIZAkKUUhHVsNfbF8QV5hgO2LUmAcjVtzyUJtlqS8IuJjPDjmk5PF4i%2F7CLKKSldwDi8XqUnqeID6ua9e81t2ipBe6WtjKqWR%2B7vTuvyN3%2BPoK4NR6V652U4Ery6QWm%2FhnNc7u7cDAdA0ZM5bSPOlbVHUNeGo07F31VVWMXINChsJybz8dmNucUrNc3G7tNsqu4njGjSsJE2Gx%2FI9TxvibKrm4dxe0X54mYsFR20zSvLo35FUMf%2BqFr5ezmqk0mx17oQUUr%2BKIK6Vp06ePmEabCQius2Wc5CoFIgPDb%2FB6TEp6urr9NNrHbn%2F1Q2PN2SKRvVwmBfGq4MvTAYqiT4lOb7D9lGodcJf6ir%2B%2Byw3G8quprzKfWzpCjtaQqr%2By19gcctHTzzdLJf5ZVeXaLh2%2BBaWUUOe43rlfu80KE%2BBO61qAC%2FLUMDnrVPVNe6VOl1lSebjH0CGviu6BR1PKyaUuxnM4wDNg0678GM3zYv5koRThHUtaGoFFpJ1BRLFDOMuDQaJSPM3QApb%2BBrFg1YveZunNdzxEtcNCCvGjANTflNrzMEToeM8BIWeclphY1Gj%2BaQYJ%2BkrncPurg6XzkOmoZsZ21LElRJXStPTabfUZJhTSgMt607Pnn3CaRpuLr%2BZ7A46KpM%2FRxhlzu3NzjuF8jZJSW03sEMWvL2ZT2XvrmXXc7jKpShbdTx7aGjjmb8VdYlSN6P1yeMsjjBdcR8hS7mmFUKoRff56kxZ5f59LYgr%2Bhru3rLn%2F3%2F3sbqDtiYo%2Fc9ZKQ9KnTLVk2Ncn23MzM5yU1uDzATDwxpJsqAtrWZqJL6NRPvBDeDB%2FJaXl0Vlka5ptHZnvneiW4nu99O%2Fqzvfhs7OaBIuPcN06HIumxdTaiuiEReEXSAmbCvm%2F%2FuUYC6%2BScp4OP%2F%3C%2Fdiagram%3E%3C%2Fmxfile%3E)



## State Variables

  *   chats: Stores the list of chat messages.
  *   newMessage: Holds the value of the new message input.
  *   showDate: Tracks whether to show the date of the last message.
  *   unreadMessages: Stores unread message counts for each user.
  *   lastMessageDate: Keeps track of the last message date.
  *   selectedImage and imageUrl: For handling image uploads.
  *   recipientId: The ID of the current chat recipient.
  *   selectedUser: Stores data about the selected user.
  *   chatUsers: List of users in the chat.
  *   channelUUID: Unique identifier for the chat channel.

## useRef

  *     chatContainerRef: A reference to the chat container, used to scroll to the bottom of the chat when new messages are added.

## Functions

  *   getUUIDForUser: Generates or retrieves a UUID for a user.
  *   generateChannelName: Generates a channel name based on user IDs.
  *   handleImageUpload: Handles image file selection and sets the imageUrl.
  *   fetchChats: Fetches chat messages between the current user and the recipient.
  *   fetchChatUsers: Fetches and processes the list of users that the current user has chatted with.
  *   fetchUnreadMessages: Fetches unread messages for the current user.
  *   handleUserClick: Handles selecting a user to chat with and marks messages as read.
  *   sendMessage: Sends a new chat message.
  *   updateRecipientIdInUrl: Updates the URL to reflect the current chat recipient.
  *   isToday: Checks if a given date is today.

## useEffect Hooks

   *  Subscription Setup: Sets up a subscription to listen for new chat messages.
   *  Recipient ID Change: Fetches chats whenever the recipientId changes.
   *  URL Change: Updates the recipient ID from the URL query parameter.
   *  Chats Update: Scrolls the chat container to the bottom when new chats are added.
   *  Initial Data Fetch: Fetches initial chat users and unread messages.

## Main JSX Structure

   *  Main Container: The top-level container for the chat component.
*     Chat Heading: A heading for the chat section.
*     Chat Container: Contains the main chat interface and user list.
*         Pages Component: Placeholder for additional page components.
*         Chat Section:
*             Message Area: Displays the chat messages and input field.
*                 Image Display: Displays the selected image if any.
*                 Input Field and Send Button: For typing and sending messages.
*             User List: Displays a list of users with unread message notifications.

## Detailed Functionality

  *   Real-time Updates: The component subscribes to new chat messages using AWS Amplify subscriptions.
*     Fetching Data: On component mount and when specific states change (e.g., recipientId), it fetches chat data, chat users, and unread messages.
*     Image Upload: Users can upload and display images in the chat.
*     Message Sending: Sends messages to the backend and updates the chat list.
*     Unread Messages: Tracks unread messages and updates their status when the user selects a chat.

This component provides a comprehensive chat interface with real-time capabilities, user management, and seamless data integration using AWS Amplify. As a new developer, understanding the state management, data fetching, and real-time updates will be crucial for maintaining and extending this component.


# GraphQL Mutations in the Chat Component

The Chat component uses GraphQL mutations to interact with the backend API, specifically to create and update chat messages. Here's a breakdown of how these mutations are used within the component:
Importing Mutations

The mutations are imported from the ../../graphql/mutations file, which contains the GraphQL definitions for creating and updating chat messages.


```
import * as mutations from "../../graphql/mutations";
```

## Sending a New Message

The sendMessage function is responsible for sending new messages. It uses the createChat mutation to add a new message to the backend.



```
const sendMessage = async () => {
    if (!newMessage.trim() || !selectedUser || !selectedUser.userId) return;

    const recipientIdToSend = selectedUser.userId;

    try {
        const result = await API.graphql({
            query: mutations.createChat,
            variables: {
                input: {
                    text: newMessage.trim(),
                    userId: userId,
                    recipientId: recipientIdToSend,
                    isRead: false,
                    createdAt: new Date().toISOString(),
                    channelID: channelUUID
                },
            },
        });

        console.log("Message sent successfully:", result);
        setNewMessage('');
        setShowDate(true);
        setLastMessageDate(new Date());
        await fetchChats(recipientIdToSend);
        await fetchChatUsers();
    } catch (error) {
        console.error("Error sending message:", error);
    }
};
```

## Key Points:

*     Check Message and User: Ensures the message is not empty and a recipient is selected.
*     GraphQL Call: Uses API.graphql to call the createChat mutation with the necessary variables.
*     Update State: Clears the message input and updates the chat list and users.

## Marking Messages as Read

The handleUserClick function marks messages as read when a user is selected. It uses the updateChat mutation to update the isRead status of messages.

```
const handleUserClick = async (userId) => {
    setSelectedUser({ userId });
    const channelName = generateChannelName(userId, userId);
    setChannelUUID(channelName);
    updateRecipientIdInUrl(userId);

    try {
        const unreadMessagesIds = chats
            .filter(chat => chat.recipientId === userId && chat.isRead === false)
            .map(chat => chat.id);

        await Promise.all(unreadMessagesIds.map(async id => {
            try {
                await API.graphql({
                    query: mutations.updateChat,
                    variables: {
                        input: {
                            id: id,
                            isRead: true
                        }
                    }
                });
            } catch (error) {
                console.error("Error updating read status:", error);
            }
        }));

        setUnreadMessages(prevState => ({
            ...prevState,
            [userId]: 0
        }));
    } catch (error) {
        console.error("Error updating read status:", error);
    } finally {
        fetchChats(userId);
    }
};
```

## Key Points:

  *   Select User: Updates the selected user and channel UUID.
  *   Find Unread Messages: Filters chats to find unread messages for the selected user.
  *   GraphQL Call: Uses API.graphql to call the updateChat mutation for each unread message.
  *   Update State: Marks messages as read and updates the unread messages state.

# Redirection System for Starting a Chat from the Listing Details Page

In the chat application, there's a redirection system that allows users to seamlessly navigate from a listing details page to the chat interface with the correct recipient ID. This functionality is implemented in the handleStartChat function, which is called when a user wants to start a chat with the listing's host.
## Key Components and Functionality

1.  Recipient ID: The ID of the user (host) with whom the chat will be initiated.
2.  Navigation: The use of React Router's navigate function to change the URL and direct the user to the chat interface.

**Relevant Code**

```
const handleStartChat = () => {
    const recipientId = hostID;
   
    navigate(`/chat?recipient=${hostID}`);
};
```

## Explanation:

   ** Extract Recipient ID:**
1. The recipientId is set to hostID, which presumably comes from the listing details.
2. hostID represents the user ID of the listing host.

**    Navigate to Chat:**
        1. The navigate function from react-router-dom is used to redirect the user to the chat interface.
        2. The URL is updated to include a query parameter recipient with the value of hostID.

## How It Works

1.     User Action:
        When a user decides to start a chat with the host of a listing, the handleStartChat function is triggered (e.g., by clicking a "Chat with Host" button).

2.     Setting the Recipient ID:
        The function assigns the hostID to the recipientId variable. This hostID is the unique identifier of the listing's host.

3.     Redirecting to the Chat Page:
        The navigate function constructs a new URL: /chat?recipient=${hostID}.
        This URL includes a query parameter that passes the host's user ID to the chat component.

4.     Handling in Chat Component:
        Inside the Chat component, the useEffect hook monitors changes in the URL.
        When the URL changes and includes the recipient parameter, the Chat component extracts this parameter and sets the recipientId state.
        This ensures that the chat interface is correctly set up to show the conversation with the specified recipient.

## Example Scenario

**    Listing Details Page:**
        A user browses a listing and decides to contact the host.

**    Trigger handleStartChat:**
        The user clicks a button to start a chat with the host, triggering the handleStartChat function.

**    URL Update and Navigation:**
        The navigate function updates the URL to /chat?recipient=hostID.
        The user is redirected to the chat page.

**    Chat Component Initialization:**
        The Chat component reads the recipient query parameter from the URL.
        The recipientId state is set to hostID, ensuring that messages are fetched and displayed for the conversation with the host.

**Conclusion**

This redirection system effectively ties the listing details page to the chat functionality. By passing the recipient ID through the URL, it ensures that the chat component can correctly identify and display the conversation with the appropriate user. This seamless navigation enhances the user experience by providing a straightforward way to initiate chats from listings.

# User List Functionality in the Chat Component

The user list functionality in the chat component is designed to display a list of users with whom the current user has had chat interactions. This list helps users to quickly select a conversation partner and view unread messages. Here's an explanation of how this functionality is implemented.

**Key Elements**

1. State Variables:

*  chatUsers: Stores the list of users involved in chat conversations.
*  unreadMessages: Keeps track of the number of unread messages from each user.
*  selectedUser: Stores the currently selected user for the chat.

2. Fetching Chat Users:

* The function fetchChatUsers retrieves all users who have chatted with the current user and sorts them by the timestamp of their last message.

3. Fetching Unread Messages:

* The function fetchUnreadMessages fetches and counts the unread messages for the current user.

4. User Selection and Chat Opening:

* When a user in the list is clicked, the handleUserClick function updates the selected user and marks their messages as read.

**Code Explanation**
```
const [chatUsers, setChatUsers] = useState([]);
const [unreadMessages, setUnreadMessages] = useState({});
const [selectedUser, setSelectedUser] = useState(null);
const userId = user.attributes.sub;

useEffect(() => {
    fetchChatUsers();
    fetchUnreadMessages();
}, []);
```
**State Initialization**: State variables are initialized to store chat users, unread messages, and the selected user.
**Fetching Data on Mount**: The fetchChatUsers and fetchUnreadMessages functions are called when the component mounts to populate the user list and unread message counts.

**Fetching Chat Users**
```
const fetchChatUsers = async () => {
    try {
        const response = await API.graphql({ query: queries.listChats });
        const allChats = response.data.listChats.items;

        const uniqueUsers = [...new Set(allChats.flatMap(chat => [chat.userId, chat.recipientId]))]
            .filter(id => id && id !== userId && id !== '7e50fbfa-3b06-486d-a96c-21a3a93b1647' && id !== '383e96b7-7cd1-4377-83a4-5454ed9c9374');

        const usersWithData = [];

        uniqueUsers.forEach(id => {
            const userChats = allChats.filter(chat =>
                (chat.userId === id && chat.recipientId === userId) ||
                (chat.recipientId === id && chat.userId === userId)
            );

            if (userChats.length > 0) {
                const lastMessageTimestamp = Math.max(...userChats.map(chat => new Date(chat.createdAt).getTime()));
                usersWithData.push({
                    userId: id,
                    lastMessageTimestamp
                });
            }
        });

        const filteredUsersData = usersWithData.sort((a, b) => b.lastMessageTimestamp - a.lastMessageTimestamp);

        setChatUsers(filteredUsersData);
    } catch (error) {
        console.error("Error fetching chat users:", error);
    }
};
```

**GraphQL Query:** The function sends a GraphQL query to fetch all chat messages.
**Unique Users:** It extracts unique user IDs from the chat messages, excluding the current user and some hardcoded IDs.
**User Data Aggregation:** For each unique user, it finds the timestamp of their last message and stores it.
**Sorting and Setting State:** Users are sorted by their last message timestamp in descending order, and the state is updated with this list.

**Fetching Unread Messages**

```
const fetchUnreadMessages = async () => {
    try {
        const unreadMessagesResponse = await API.graphql({
            query: queries.listChats,
            variables: {
                filter: {
                    recipientId: { eq: userId },
                    isRead: { eq: false }
                }
            }
        });

        const unreadMessagesById = unreadMessagesResponse.data.listChats.items.reduce((acc, chat) => {
            const { userId } = chat;
            acc[userId] = (acc[userId] || 0) + 1;
            return acc;
        }, {});

        setUnreadMessages(unreadMessagesById);
    } catch (error) {
        console.error("Error fetching unread messages:", error);
    }
};
```

**GraphQL Query:** This function sends a query to fetch unread messages where the current user is the recipient.
**Counting Unread Messages:** It reduces the list of unread messages into a dictionary, counting unread messages for each user.
**Updating State:** The state is updated with the count of unread messages per user.

**User Click Handling**

```
const handleUserClick = async (userId) => {
    setSelectedUser({ userId });
    const channelName = generateChannelName(userId, userId);
    setChannelUUID(channelName);
    updateRecipientIdInUrl(userId);
    setIsChatOpen(true);

    try {
        const unreadMessagesIds = chats
            .filter(chat => chat.recipientId === userId && chat.isRead === false)
            .map(chat => chat.id);

        await Promise.all(unreadMessagesIds.map(async id => {
            try {
                await API.graphql({
                    query: mutations.updateChat,
                    variables: {
                        input: {
                            id: id,
                            isRead: true
                        }
                    }
                });
            } catch (error) {
                console.error("Error updating read status:", error);
            }
        }));

        setUnreadMessages(prevState => ({
            ...prevState,
            [userId]: 0
        }));
    } catch (error) {
        console.error("Error updating read status:", error);
    } finally {
        fetchChats(userId);
    }
};
```

**Selecting a User:** When a user is clicked, their ID is set as the selectedUser, and the chat view is opened.
**Marking Messages as Read:** Unread messages from the selected user are marked as read, updating their status in the backend.
**Fetching Chats:** The chat messages for the selected user are fetched and displayed.

## Conclusion
The user list functionality in the chat component provides a user-friendly interface for navigating chat conversations. By fetching and displaying users based on their chat activity and unread messages, it ensures that users can easily manage their chat interactions. The implementation handles data fetching, state updates, and user interactions efficiently to create a seamless chat experience.
