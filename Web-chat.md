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

![class diagram web chat drawio (1)](https://github.com/user-attachments/assets/bd4ca258-1026-432c-88f7-64d764a0dc0f)
[Class diagram edit link](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=class%20diagram%20web%20chat.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22GRiWEWmqxBbGfWWARzwO%22%3E7V3Zctratv0aV%2BXcqqTU0T1iwA7ZFhgbtoNfTslCkUXrQ2OQvv6OsSRhhERsxxY4WKnsHdSsbs4x29XoRK2MVudT4%2BFen%2FSs4Yki9VYnavVEUWS1pOAf3nH9OwWt5N%2Bwp04veOnpxrXjWcFNKbi7cHrWLPLifDIZzp2H6E1zMh5b5jxyz5hOJ8voa78mw2irD4ZtxW5cm8YwfvfG6c3v%2FbtFpfB0%2F7vl2Pdhy3I%2BGN%2FICF8ORjK7N3qT5cYttXaiVqaTydz%2FNVpVrCGJF9LFL3e24%2Bm6Y1NrPH9JgdzjdDxZOObF%2FNwbrFoje24svso5v5pHY7gIRgxKzg1zfuHM5t%2F6s1XQ%2BbkbUmS2dEZDY4yr01949Tp4IuHavHeGvQvDnSzYoxmqGYRXp%2FeTqeOx6iEeybiBx9N5wHAlH3njmiWDOqfWDO9chsOUt27pxiry4oUxm4e9mQyHxsPMuRP9Y8GRMbWd8elkPp%2BMgpeMoWOP8dtEXdY0HJPfK1nDdZzMAeUfrencWm3cCsh%2Bbk1G1nzq4pXgaSkfQCCQAS24XD4Ban3vfhNMxXwA5ADE9rrqJz7jR8Dq17C9EGP7iYKhShWf%2BWivjKvydGq4MQBg1HPBv%2BlkYFUmwwnIVh1PfEQ4w%2BHWrdmDYTpj%2B8L6xWFpT3eugpHy1gTU%2FDUU4nHv9HrWmAydzI25cbdG18PEGc8FJXKn%2BAuCVaRvuZMc%2BlTBtfx0jb98fTrHcNBNwxGsswCNpUV4RJgMxp0u7525dY1u8c4SmoxwnI9CqMYx8Htheh4ZARKU%2FMuQoEppAaG4AwjLmW7NZkI5ZkjYAxJyh0aCsgsJo00cgIbgVwaE9IBQPDgQ4i6BD4TFzDqz5uZ9aCO%2B4Ma03vuPj4xfi7E5dybjDBvpYQPe5aHBkU8AxxbDh47PSMHw0GmWEzjUM2b3Vi%2B4GBp31vByMnMEiNTq1B%2FN2kEbCkCcklgO3PNycHsE9g83cNOePAQVRoGUjyHiOaanx0XthVyUU%2BPiLvfv3hiDmoGAV4aOOfgytUznwQENKOmZbKeHioN7AHJpVyxYn1sjxIJZKPjmUFBWt2JBOSEYlPMJbC%2BlFQuG%2BYmYMgiY75v35l2f6ZVMAbxUAZReDI3dsWAiENKz7XH5%2F%2By2%2FdVMTFDiiUxMz7QrO6QZQ%2B1Z0y%2BBt56U2Mtk%2Bd1gkD%2B4LKsx9lo92wotNEh4P7EnY2NYe7oLxiyAkVBon965mAjBI8X61nzuBhQ2FvNJlJ7Wypn%2FZHGwy7%2FqBpXxd3W1eeGGF%2BNemXl6XPYcYzQZ99r3zth%2FcOYMd7MqsL2zyWJqWi%2FgHnwM2%2Fotm4MMCAn1WyZPraExdx6jMwRJLAyKXhLgGz6AIknfpI0%2FuahHIEvfSht%2FiqVoA%2F44gjo38%2F2xZuSoq6EUt9Dmky5WU5DrW78WyOfu8Wi5LZ8mOhOBH36VT3BeE%2FMNCNdiiu5KqLi4m5optj%2FxVBWpEOFqiMNNnabsU6epub9Hp2G8G4V42Q3r48VTMXG1N12ohlOoz%2BrCXCq68NWqRSpGVYsqbU1yvrJAOrooJOuGLqrcG%2FOZObWscTaJmsok6jqQfi5fomhpRc7qLl87mDrLZlH%2FxNtWXw6NjzKLmo%2FLvw%2BEsbWMTKNeZ9NnKWPh4FnUvLoDC9mM%2Bn6RcPCJVHUXEsKJ1NBMfMmmUPeGisNPoaq7FloAFtdw9ANUZKDYIyheOiObHiiSZmQ%2Fde79D7hYOPS8ej6ek%2FJF2%2Bj1GmtX8EtkRZU%2FsRYI%2B%2BME9WeCnh5EDu8U7IKIv%2FQiwQA8TCcjZ2ZlsEgxgDy8UxBfV9WZWVkq%2B31S2dtJwfVMyAa%2F98ruXCnG2Q%2Bbyn5RSnqd8V5frKv%2BTb57J2%2BfTWSH3Ho2kR0qg9Qn9eRSKTptF0GciqcFWVOKOf%2F%2FxWj9O%2Bb03is%2FHVJrKz%2FdeRhOjF55PjfM%2BxFYkC3xSmWJlya9NFMtp5Wp1nYlKCHCYZrayBJSr%2FEy1jL196SptV3zFQuhCDrTYbbJYz9QOHiWWtu1ApwKIQPC3oBw8HhU25WNPFHyxohkGN%2FN%2BM9iZnVCNZHlJveHkMMnrLVsz8%2FbuXjwPT%2FartkoP%2FFU7m0EAl8i6cioHshkPUWUHN4vSNoDsIGSNURmX0TokOUo94aNw7sK8Y3BWY7y%2FZbblrbWtynxrMF%2Bc5TxpJF5b8yD2YksV5RKriifsKoxeQORklauKLcrVxSZtpxk%2BwFfpfBzr1b4B98PmNuVLjLWXkCGhf1g4aXbCtPDQhYDvpmJCQ7cfveG5nYl%2FbK9oXuU5dLBZbkYY%2B8%2BJ59PNqae1xPRz%2Byjis4qP22qOtQ%2BqtA0Pj%2F9HGRd3m%2F6%2BW0L1OI%2BfbZp8n03TW7N%2FeaLcWnf667JfNxy31h31xNzYJFwZHMWy70H7%2FNbrFdy8VBuz8d85uMG%2F%2BtJtj3tTQZ%2FLU9%2Fz7x%2FIemEn0%2FtvL%2BeiS%2FNzKfmvBeTMvP5IQfdcx7x0%2FbHvz1bQ%2F9%2BrfAvp5NHB%2BYe975UJqMHCO94%2Fp94odj10K%2F8LNJUpjLSQlvC%2BTF73sW4a1lAcM76GlHRQ0Cz%2FQvp4iIhdtwzLnbND%2Fac2TY0MkjsAxLy4d2LXRMGs43NLKP4NvjoIoMESyZu3U2372RmaG%2FYOvh6hEJ8DiKMXrKo9Z0yFpGoVU6YgFwvYI8sVk8tai38Zt88XI1saeqfCP9akN4StiYCIT3Z37VVcmYN4WdYveCc6gwS%2B4JEgjnYMyR2fZtgCxINY2RloNgPKBKmNfcMimxu%2Bs1MTFplnsjF9PJbSUnKHd8kMNeKH1KzPqicQp%2FlIfYi80lB536Fvrgr6IzAhR%2BxCyPQGT1y%2F3eGkv2g5OD%2BQjE7VuftXHypgU%2FPNMSTAJGvFT59qlKCaXia1cgkOzVMJCSi9yzZuyYotg%2FezSCxp3TB4V2CpLxRKtOhGYpSQ9HBXYZwG87xro6MM%2B%2Blyx7DWeFnlz2G3vkHWfZYko%2Bdp6mveFVeyvpwzdlHYX3c4c9Y%2FzrWh8fcP8%2F60sdifdwfuIEly5Y6v8vEYTGcB%2F7N9xgKezXc8emijN2psVs5NLsV7bDbWP7kc0Cv1Ozk8pkxcoa88d0aPlrMJSWwn9chanvWL2MxXINkYwVEbJXDG7yB8Otbz9oEJbQeH8QoKOEJFx8BNnIGm51s%2Blgbp9Y9%2F10meXZvPPCnMxIr3dbJ34utXPFdsMjHTyKfGubAFgCL82I7fTwn3E6N2QP3W6vVX86KoDwVDZbDuwIRPUeYnspsdrUQRzxWv%2F1f%2BCabgGU6Ucv%2BpXI2e7RPlNMV4KpULr83lFv3VLu7WS1M70G7Ox8uDE9yjO9XklmdPF6oPbXn5lTdzT2aI%2FNRbw9yzeuS%2F55bt61zeXY31kv10b3U%2B17OX7gllDAXPU9f3Kk%2FxhdefalXy4%2BmejuuO6dLc%2FSvd%2Fvzh3LbOfPM83%2F7vbMf973z4ePl9Q%2BtfTMc3HTkh9tK3e6NhsOe9OPRqkqOXikv69W63HDKbqPddern90Pjpjfp8Vm%2Fo6Be1bi5kozwuq8VUad0d97BOFv%2F9tr12lXubnQ2v5OuKpeVkmT8vJrdtrXi7fm%2FI9PTihzN7c2Ze6X%2BuL89Hw7vxi3buGlhVDWn%2Fn3gXl7Xlz%2BuMdpqvVTv15Z6pcP7K9xfYXRD9EDT2%2Bxpx7nsr7zeeWlZPy%2BNbseNoeileL8h3anleVcpze5U1OPo7lW7rrY6LecCfTDVq0ezcvp4O7oFhVob7cTKyXq%2Fd3416IpyF8rq4W7077056Lndm6uH25ucdNlfPoZju2XdI1C6cjq5vRmOje%2Bsm9QElZXhoHdur69vR8PZHfrb%2B%2Flj9k%2Blcf%2FPdf0R41l2f15N6ue3D3fnS7TfQNu3ov36OeoaSKtGv7to9E1Zr7a0i2pNbVxr6GNZ06t1u%2BXVZFznmm1davTrM71tSxd93OsPls1KeaUDKY227TWrAxdltWZFU1E2p3umrbdrLt6V9KoZe9byBsuLfjfXqOpSsyrq1S76pqtXB17DLSt41214ttfwTIVlGxVt1Wjrqu617EbbRJtAcnuwarjLVcPr4Br97te1em0pN1xNbornNRVlc7qj5fR2WWpUbbtd7ahod6l7uN820S763R8ABy2pWTmtirr7ZU%2F360Z%2Fahwfxt5a1atmDu%2ByXb9sv7a6AO11QX%2FQol1f6O3WsuHVt56dVnFf4jXqUkW97doCaHcF4qs1peFoiu4NNPQRZcso28k1PN1jvVv88cfTH0gYH8bjlwUNlqJs25QvWG%2FVXurOqVGvrfmr6X1RXkJ5qeHV3IZ7quN976JfVsEDKXyme10P%2FWTd0BwaxmO7jQroXK0vGlVzpffJv%2B1n3QWwoKKPap3lrjW%2B7zYEb1ukmwTaSmKsrga%2B1hXUhWcdtF%2FHWPCspoOXtUWz3QJdWiv0h7wEDiBLAk%2BRvipoA3TsrgSNgEPgjGNEnV3QmtqmDCyR9tFywBJo1RL4DcqRtmE5YkdqXic%2BQx3g%2FQbd0IYUx1iUNk3gArxim5o%2Fxo2%2BQs4Ebaq2rLNN4q1v5ppVG%2BOvA4Ma8bFC%2FXhWVnWH2AFGgakm%2BdE3UX9H8zHF%2B2XUA%2Fr68gH81zFOyG%2B1LuSuIXBXzjUc9ov9qFOuPPRLFvSsDhQxHvRfr3YU4N4v44TjsIHLgVyvdojvUH4glwO3cX2qh%2B%2BiHOoG%2F9o1Oaw7pD3awPN1XxSBn76%2BoFyhnBLUvWz4vPQoc6gLtKR8skxNCfi%2FavJ%2BlXVB9ryOjP5ooj7QArKFPg881KdQxptVHXKjrzHHsTevWSfLQoeFZasDlIW%2Bw5iCvnhiTNUO3qurkLV1H3VP4Bs06EjgP%2Bga0CAcF3nUbq1I1ycad0NZg36wpSdainrQT1sFNkOa%2Be9Vu%2Bw%2F9Vfwbs1jm9CPwFpAF%2FRRb1Mf6xrHHqWjeN9tVk0v4T55u2xG6bvSqa8hQ9CVIX01oaMwLvRnAXzjX1MN6Av8dQL6ljEOE7LRxRhi9M3RDoD%2FkIdBboO%2BOWBDQxm2IW3Sl7hDO%2BhHx6PsbdCXcrcUejKCYdKXuCwr%2BC2DjyGG%2Ffehx2ErQt4G9dMud5XmE4YVykCzWkYfytIThrtC7iEbeGZvYli8D9sBWTPdTRoT23ifOlLYAr9MF%2FReSg3KGXCGdsAXG33uuriWm9SNnr1oVLbsirhHnVaH3rCBcxv0XHqgKXWrRBrqtAWeOaMuYT9hWz3WA9riGvJb7WIcLdiJLvirA7fCjsjoP3Qy6uh3ZuwjaAr57wh8oX2Mu0a7oDavRb%2Bho0F32BS06zZ9uYYeH6DdFrDRgpy0JN2N9j%2F6DLTwBgvfVmPczpL9V8Ef%2FNciTiO2GnIE%2B4N%2BerCNkA%2FqRvBt5dt5wZecoAdsV8vbKgu7App45DF0JMag5Xx9UwctoGv76E%2FVhh%2Bob%2Fkt0WeweytfN5qodzBrUl9XaXvLLm0G5a9Z7ch%2Bn2L1wobAfnrAgrPUgCdJ6MJqXYXfgrIt6lfwn%2FJno%2F%2B0PR3IjfDDVkJ3oizHA3xQ%2FjT0Xw7b1ak32jUtKKs1wWfYge3xRJ5t%2B2Fb9W75YTb1pks95dsS2pulin4Br5BNYcOF%2F4V3Bxj7QEE7wF0r5nehnxhrF%2B3ARlQocxG%2FK5BT6Pg2%2FAnInuC11wl4PQB2deqmpbBPfeK8Rd5DfoV%2BcYXt9XToaWE%2FoKegEz3quzLGC5vRbikNgT%2Fq5xqewY4KvQZfEjgHXyDDpNVAAs5l31csw4%2FR2SevQZrTHgha1HOBvgRvB0v6qJCnpa%2FPcL8%2FoJ6FjmzBp2551ImCzuA7dKaru%2BQ920VZ%2BLh18gk6GHYd%2FnJn5vNP%2BBqwL9BpDuw7eQ2aX7Ad2gePfewQ9%2FS1XPoEeM4%2BQ09AxqlXnG2Z8XU8fBr4j7a9xYPAlnQp4%2B6aB09lUR%2FojPZBK3tLjkEH8rdMHElb%2Fkv0Gfwhjh00op9HuwP6wJeq2gr8I2IX%2Fac%2FiPeug7LQldC99ItcyhD0GfhF31f3%2FeYqfHXKU5%2FvgvftMvsLX5B%2Bcxe6tiPkyY9H2H6NZTXKCGyV5uss8AP%2BQrPt90lgStDC3o5rIs%2FicQ3rhd8P3MCmb8c1HnVuU%2FhD3VCe0O8O9TbG1A3lJvANgDtgsRmXl8A31ykjWlxeMK5r2gXEHuRVVF5Q1qZOBl3A55i8dJakKTAOmur0a4FD1O%2BVXeGfO8C4B0zDNxF2FOPEtSzq7ZepS0DTmreNgcizWoi1Fuqi%2FoLcC1y2ZOrNdlXoXJmYhy2jT6jSFjG2Ii22%2BMH4AjhB7CHsgNBD9AOD%2BHWzbFn1662DH2XfpxSxiSkL%2F7RPvwVYa8M3dwOfsqpDtnxfDjZEQ9wC3WfLpEVT2F4bvnNMzkSsAn1EGxF7JvR6v7P04%2BLt%2BJS6wMRz2M%2FKtt2C3qIu8FhXPRZvbz4D3mlbQRPECh7rpa%2FBeJqxSxhjAu9BDgBlSWv2GfV2FfoKjHWaldC3b1E3Ud9vx6f%2BeNodoY%2Fi8amIo1b0r6kHg7ppJ4K6RVwMfdXy4%2BKKRv2jNISMdoTPA35oflxMPUJ%2FuSMFsSL1J3At7DQxBN6JrBPLgq70DVoK5RvYWFDfwL%2FJBbwjrqHLOxgv%2FVn4tugXdQ7s5ELkHtq20Cv0QxAj058T7Qq%2FCbilDIt8iUOZRp%2F7os%2FkH%2FraoQyIdvQq%2FMU2bQJ9RNhA9FHEfpAJEcPQn2a9FZHHQAxl%2BuNxhb6ljqI%2B0ES9kDW%2FbDTGh7wzTqFOXfOP8W9zK45%2F4g94Lfgj9AzGCp%2FkbGK32zX65fB1YQfb9JW7vm4izq9FHKz4%2BSDoP%2FrwtNvwxanT%2FFiXumwAvaPTbiuMr2GrNOYu6C9cME8G%2Fx%2F9yom8k1cHPvVc3Y%2BhZcYSsKloF74f2qDP6dcrYmrwvjVjHAv7w5jXrQfYFXz34wPwosPYXA3qRJmy4tdJn7DG%2BHfl6xHmtsoa8w%2BN6yWxJwkfpF%2FTBN9JN8%2BGH1uGvBPH8O1o7%2Fxcicv%2BNqsiNghiIMZbqE%2FUzfyPiCVU38%2Bg3wFbA99QjIe%2BBPQQ%2FALyfhnEhiLGQFn4OwNff9MGVunrwZ5Brwmf32G7NmWM7UJ%2F29BRuhrknajvQFP4D6Jd0hF%2BCOyIKEt919cZQ7EsYwLGL1qDMlKlvgOG%2BqYU%2BBnANOKzYLxC30FWm75O9ujfQDZUf7yDkJYrfRsXAleI7VyRM6FuBi84fpNxPvNWKF%2F37RD1BjHr0S%2BtMx8h%2BK8zpoI8N9hn8LUp9ATihj7lt04MAzvsM8tS1umvMeYTPoPQv7rIP5ma0K%2FEmaBXHTJJnc%2F8ZkJZYoK%2BVnUQlIWvX63lRC60TR%2BoS%2Bzlgj5R9yhNEa%2FRj4Gswx4JncLxtKkHB4yf6IuwDU8Xss0cHmVGxCqoF31odzz6kiI%2FC73QYOzvy6%2FX5Hj6NnVO4O8BJ4j5%2FDyV8J9oT1bC94KtB3%2FRZ1%2BOdJEnEb6X8CXJ04aI80W8AnkFzaGnfOzYtIeqr1NqIn4UOViBSdQDHxryoq59Osq97z8RO5KIXQR%2FWLYssU%2FC3yH2RSzaCp5R%2F%2BtBvS3y2aMv2A58OOYVYS9m1MsYMzADnSFsCX0tYNuDb3m99HW6p0OGOqQx6SRTL5BO1P%2FMNYMWqp93Kwu%2FUmcMXqWdYZ7aFmNt%2B7lryKq%2BZMwXLct2bfjc9FfrjCHY7hLyRztL%2BczpIg4wqStEWdgF5kYUtit0EH0x6Hu0mxMyxH54woaF%2BQrIHGJy3z6Qz1rdzzlC71MvM8fAerqUF7kR1usJeaKuEr4jZA%2B0qIvxiD7Bh2NsgvvEODDVkpjDC%2FPPkGvI4lID3VSRC4Q%2FBt661F0YO%2FMO0WfV%2BtLPrdY8X6bL7BN8DIz9Gm1R9zB28gaaHx8yz0w%2FCjTslwUmMI5cEP9pzN1QxoJ6gbWuTF1DWyDyvrDBsOUu9SHzq5zd8mPDMmWQ8oSx%2FlbPMD%2BuiDimjfH6djfnzzWYqsiH0a6KmM7MEY%2B0fyJ37rWCOK0l5hl8v3SgCRxAXzd9X82lbYN%2BdZmHpT1HPdCn9GntJeNw2CHhY4gxoQ36M%2FSzG8JPoN8wCHKs0O%2FgS4MxxDX9mg7Hz2dLyjv7AN8dY2%2BthPy2W8GcShd8xz3mJenPUl%2FBn%2FXzv6RjR2Xsd%2BOcNhjD6YzvvW6Q7yQu4I9A5mH%2FNN8nh38l%2FBrmg%2BCnQr5FDtVjXge2r93NBTlLYA0%2BK2wFxrBgTkv4Cnwm5MNkHgHPGGdRHmxfx0AvNgWeGPsQt5wzGWi%2BD8c2db7r54K3eEMbCrlbUseGvEHZgDf0l4gL%2BNnuNm9qEnFMHQuao13O89QZcypBfjfHXEyDdbtJmCF%2FGCNRB9PnjfKhKeyoKdF%2FFvk%2FQQ9bC3IqzCkAb4hHgNeAjuAv6UgZqec4t8bcL%2FQT%2FQ8%2BW%2Flt0heuMyaO9Rk8Bi1EznQlaMU8B3N%2FbZHnyDF%2F1xSyqINW9A8FFkkfX0aAYdB3xZj1mbFGeMQYEL%2BBuS51slF3iifK6WWlNOasJueRL23OwPPve6x10rY%2BxSAXpUJssVMxYbFTMbXFTmp8d6xtja2pMfzqn6zjjO2vD9NJbyE%2ByPV184hPHsqEe3s8LSVhFd1BDlB53yVwuS1UFBK%2B66kmH%2BitpYaL%2BDZYc81x7o9%2B29rHZ3Yz%2BstRPuICyffZv%2FIkdm85NSURE6l9vmO94C4OCatXfvNXGjJEvBYR4VnhB0REfCF8cJRSBoY9g6EQPw5832BIWsjoH6z3gNtcGPj1YfR1NnSCpZz5%2Fy0mfIpe0uBJwW709f3wID5uvP1auNMM4%2FFx1pva%2F3scTHr90SxvuyC09rVnPVrDCdv4sj6G4elEv4ed5%2FllXsqbvJRiLu67qolfH0%2FtQDdFjR%2FbxJM3pC%2FhQZDvvMP20%2Bsl7cWo%2BY3bkgiS9DASP6oDGgV%2ByzCzU%2FvHQ5LTsl88aPHIZmqZzoODsWaI2D8ikjyXPSMi7rlkbuxhwLDOaBwQDfGMmGB7hoV9Y0FNSIPtGQvxABestTrT4Zt3%2F2Z4eDUeEo5w2bcvGT8R9L%2F%2FnbsP1pjnwmaI2DciwgPcDqgh4klRZ3ZlGZnvsP9QUzq4J6nGv2JiTi0jS5AfBhDqwZ1JNX6a4OKhlwHiUMmoQ3uUqpKLsT07JWJfp0RoAfGfPyUi97FOiVBDQGaw%2Bdiw%2BVgHlalhBP0XwWYDKd0IUI4YNuEHtD4MbA57rOUfwebzaRtV1j4YbJQMNn8BbKQP5tuEq4j%2BJth8QiNVOJiROpvedmr3ar8%2F%2BKcsjX%2B5%2F4x%2F2V8%2FkIn6%2FSGNiVRLnVv%2B8cSHOwwx6XtqW%2Fz6QKfahafX3c%2FnDzPxDZ8z%2FDW%2B3X0ze%2BNv5mQ8mwytb8ZyNpuDeibujPgc%2Fz2ChGen%2Bm3ruqDfdAv%2F1jtnhcuftfY%2Faufie%2F3nbavV7Fz9rKrlf7T8P9VCp5a%2F0a8uOtdswkHF%2BKek5X6pv0xNK%2BXkolFQ70q%2FcEMp5ou9Oy2fN7%2BWlHwpL%2F8qyXdSQclLmqkpd4Vfasm0FMv4JZvfeMre%2B2xQKEQXeZWUeMJkv%2FsTcvHZ2PdZVfi1IhKzTxsagrWD2dLBraWD0XTkk7DFPiK785NEbzR%2F74HrKKyLxVIM1omfH5a19IC96ztjztwa%2BZ8RM6ZTw41hL8sSC1ju36d6RkG9ZUlkIvjSm5UIF%2BHFsIfhGiPfAEqTuz4NZAa%2FI4NfwgrMfcPvBc7h5%2Fp43h%2BwMWHZZLIJS8%2BCxRdHXXbamcI4NoVRfCHSUlQY8WVX57UMaUeHNFmOL9jYN9SSPuz6nvHm4mE4MXqd6TALNI8%2F0JSlYjyBkmymw%2B%2BJpQDppC%2BaJn2%2Bkkub2y5zcmWBQm6hy3bQ%2FWVKt%2FBiyH6ccDS%2BavIJkLXV3BrPhDufofLzoPLwUWo%2B6au%2FISrPJkN%2B3ve3kMwgetwQfWkEniJEk45cCCH6j%2BVG8Znh77jwl7RXct8ATMrkZYnkT4K%2FhP2Z%2B8Zf0uzwJ88kv56PCfsq95xKzidNhiaFqP5uqkvmGuyx1QOD5l98XfOfqLLJnLFPpozyBw9j8%2FEs9TulDrmf9GuwPmX23ZnNJ%2Bxvlj48uvTheiFViOr1qstnYZ1L7SjQfFJKnMo4OCQlC4KPRu%2BuVdhflD3MJ6W3Cc%2FNU51%2Bi1Epu7X7ViawxyWwHyCxuivdP6NDEHg5kRWQGSaPG5OHz6QWkhIJgRGxnEerl4jLDIfHhcMPkFEt7FoWbgA%2F98Y8U4yfCpCHT7EWshT%2FJ8bfS1PDKeJPScDf507x%2FwEfEw7K23OKv5C0nCIpxf%2B%2FhTV1vzyTzs8UzZEpmtILAZqeoikleV6ZonllOlA%2B%2BLaUUjyUu2xeZ7sFjk5nKMrh0wapTfl1xCmRXyskpTm%2FsmAVZwBENul3cnSTfvnwc3%2BvnvRbT3qngOxdk37g83wxyyb9jkfzFv7CSb%2FCrkm%2F7bm%2BDHrHBb3DT18Vdk1fYbgzq3c66blZ7PqZIHn42avirtmrpBxtBsfjhuMHmMQqJuX6Pncq5Q%2F4%2BNK5n%2FRSKcX4%2FqIslXKUOkM7%2BDxjmAB%2B%2F1RK1Rpamwf9Vdbfsc%2FSKUeYTtHkaDoln%2FDRj2RsS0pq4N61l9hcYzFbSH1MKnitzf6inEpp127iLIr4fHA8fJ6l9JuFR1me5RNC8vB5llLSdF%2BmIT8nHD9AnqWUNEn3ufMsf8DHfeZZEj9lsSs46InA9ctmjJAti%2FuwOiaGuJfD9WPkZRKxmRQTHLOGSYWLLz2bIMVFcUnz5VrPmQXKJVMdR%2BeevPjkgPTck6SZ8lS%2B3ZKldI86pVvIR1O6siS91GdL7VhdNexCltP9LDq49GLcfpScrirt2k76krNbMjgeFxwPntNVwxm2XTrT6pXnGSY%2FEyYPntRdfw43S%2BpmcPwASV1V%2Bmwpl1T4ePDFc6qUNH%2BpZfmWY9UcB19Cp0rx6cnsg2zHCLWDn3WrSonfFHq3s24rmymULKN3cvQZvaL8UnudS81gy7sSelmu5C%2FXsU%2Fq6i9K3cm7ciVZXPr54Hj41J2c7el6OxsP%2FtFmVd61yDvx2K1MjRyXGjn4p5xVOWkJbaZGXhkAvvQ7ySnqkXh2K9saeowqQ1bSy4jjcjph%2BL9%2Bdg7K3euTnsU3%2Fh8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)


## Sequence Diagram

![Sequence diagram Web messaging drawio (2)](https://github.com/user-attachments/assets/41d3a873-b5db-4669-8eae-78d788c0fbc0)

[Sequence diagram edit link](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sequence%20diagram%20Web%20messaging.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22YVmFtqAlZWMOuMCPK-ok%22%3E7R1Zc5s4%2BNd4pn1YD0Kcj4l77rTbzmZm%2B4xBsZlilAW5SffXrzCHjT75IkYIJ31IsQwf%2BLtPMcGz1dPHLHhYfqURSSamET1N8LuJaZqOafP%2FipXf5QrCPi5XFlkcVWvbhbv4P1ItGtXqOo5I3jqRUZqw%2BKG9GNI0JSFrrQVZRh%2Fbp93TpH3Xh2BBwMJdGCRw9UccsWW56pnudv0TiRfL%2Bs7I8ctvVkF9cvVL8mUQ0cedJfx%2BgmcZpaw8Wj3NSFJgr8ZLed2HPd82D5aRlJ1yAU7zP29%2FfHuP%2Fv6Qezhc%2FfP01frDrKjxK0jW1S%2Bunpb9rlGQ0XUakQKKMcG3j8uYkbuHICy%2BfeRU52tLtkr4J8QPK3AkY%2BRp74Oi5udzxiF0RVj2m59SXeBUCKtZpv78uMW%2FXSN1uYP7BtNBRfNFA3qLFn5QYeYMLCGApI9rkjOAKU7ih%2BJwvUpuQkYzjo8CEzFnpy%2FBnCTfaR6zmKb8lDlljK52TrhJ4kXxBaMCRumaJXFKZg2DG5dBMxLwbEI0YwmWnb6Q7BznRJJGN4VM808pTfnibRTkyw1rojbS2jybs4z%2BbOTXbPBHIiD8R7G3y4US9NRrGUkCFv9qg5fhrLrDdxrzG2%2BJ49ot4liWgPacrrOQVFftSv0RQAgJgFiQLQgDgDYkbH52d6q6r1TdEgM71tS3TR9xw4iw7aM2aUT9dSqNsWNPjWHJ7OlIZn77DQYPsac3JD%2FYtmDqkN2RBSAktfT3z6J%2FmAR5HoeHqK67KCPPaiO8q4LG9hFAPVOuZpQd0t1S%2BjMvniAM6YpGwcZlEcnJHQ%2FWJmBQeTAhpxDJJK7NKo6i4nKpDykj%2F%2FP8G3%2BPSOwwCJJxCO7NjTQvLSUtDaq7yGDctlGm19Wn8Y4A6ltkYND0JVjNowBQU3XohHFbmdiQ5T2lHG9JlUucLiabkP0%2BzlaVeuGP4ASrAiXl3%2BZjOs%2Brz0mhcKL4Fz9cFIc8JGJByDaxdRHom8b6oXiitARefZfERaRWXsx%2FxM71I9RpgjdvWhKdppbC9kuz%2FNgXaCC6Wif7bKI%2BVOyzIRhxvwtYMA9yMrgis1HbeA%2BuyGAcO8tIwEje0jVzwh4JKfRPlSAygjTifz9RSbZIe22DRQ%2FKHdyD6jHOvI%2BTZEaTImvHweB7LyRh2MSfO9%2FMPduyx5mAEO0HNrrqLusIoL51lyzgLG38Pd086JYjnH%2FXRY79NixJeFOgcTF%2Fwx%2BY39tAhlkeGG9LL6M6u3YS3ny%2BLwS78VrydRgSwtnm7Y5TUd5zrF6FmAjGEjGXJdx7E%2FP6Zs%2Bg7pasB6lLksLYXQkdBXWNJQGvo5SMsG5ySFtfg28opOGwWC05OcQVaSkC6lm%2F1pTaId1ftOXqxIXnswoi6CtqLyemkCzHktKXYoUHo6ibhKMqLZlxvzeOdKnI%2BhJ09VaP9SB3HlIsysoNpVAeeHC9yg2di4pDVxvcE8IA5RGr4BHLhARJaItEz%2FlyUqJhbwcWVYlM9cpUSW9tBx6MJMpo3eDuZBPHC2gbVaOHq1mjR20q9NLeQyllVwjJ7a4uo%2BtaU9uRS5eqKjB0%2BH%2BQeU7DnwTKkGrVg5r0lSY5RV9TL%2BZo00TZwjlYDgsWdmvTe3aUBUAZAqS%2BBUZDE42Q57bthSwfJBOU%2FiQFlhEPScoVJBJcgTE5wqd18vtcLvdtAEstk8Pg9tsDSTf5A5LnwWJTRGHBHNBU%2B0yCSKam9jpYhcSHRT1NehN83czvWHsWfX9IzeTXeHt2zyKEpFgvndC0qFxIxOYC4zTbC1qgLldyrZ%2Fg5RhfZJiCxbS7W1%2FU2IQtMKVsjgwYlVU5ho3dLdL6j3ujNO1NMCSWLKWktkvBgG69Np01CGtmh5uYa3SGGBnOoGrKMkQD2nlKCIBS3c9hnDD%2BpVxULKFQaJ6Y0%2B9xEtE4b6DqGqyxKfQCmv4zrLHY09YULpUxOgw7bjiJFpt4mC25gTDWOber%2FIkmzVhzTNPP0QhtMyCdbUMBUmxtoNd%2FR5LKGapQXrY4jA3bruBoYlnsoNYRkgwXXbm2coXZFIwvl7gDCda%2BdRV6cQ1cIJrAnYeUREsDIPVOPRNQ728OMya%2FNgnX2TIoHncZ54xWsj4qdcfjWncqCJtsHEZpyyOSzIY9U2RGNeMHuN7qmh0Ekggg9S4%2FsOp0ZfIjIFiWOFEsPRefJhuX9IAWBRHVJzeD%2BEcA9S48MJ7nwrPO0lp0EroYn8x4VnvLDlvmYltqRQYmBK6sfw3ZYsw%2BcAMb6nMMbXwdbNxGtN0wp%2BtGNhzS4D1sSDJadseJudOuMD69xRErNCrIPGVXqeKSDnldd3DpCC4tx3j3TKaY7mnIp0pQJONdmrSaIOD%2BDF3jqnlbL4txSo3LHLbZ00OXajeRgFItMC%2BujRF5luC6dd0swwRlfuXUg7HpB8LCpbAFxLZiU0IE29iMzncQaci169Tf%2FecC5Ypk44A9aleNdzIBjDu8LdJyT86TbNGg45OmYV%2Bq3wKCUt1vYWrY%2FMg92D2tcjsEdqUZSdH3vZy01HKo6Wg2x5l5FGdKh7MRllUNe9ybZda2uNezLwuUB9l4gdKNChA%2BL5C5tgw958m24samP6116fkRieBZyYD1vpclLFjWVa7J6PuPPLGDQpavx45SAXoNAq3OQaBYHwOQepcWGASC5HC5AWlGggIci1djzBd7guXBEstjqs0XY1mH8OumYMedCFvYYEAyzqu2yo97DEBfxC6OnphS6Fpw28r1Pki9K9TzSqlXaQ49f4pRRwKCLinV%2FexYUi5lNCMSkxjty8npr0RFe2hJJkEU28Oai14W4m1J4Vo14l9eV7Sosmwx39ZZXwFIfesr64UnMEzR%2BnTdb2obfO2D1DspYerirnoRhKAAw7E2HG7pfrBJFyvVf1rO6%2BrjjHd%2FrY0ISbVA6fg2UOQhYWNN2VsIJPQF8wIXrKBquP%2Boadh7XidyDE9iDu2CmgLiSZ%2F9AAvOaovb0IV564SarJ6F%2BRJ1w%2Fk0RpuS3XcEhKAU7wjYtLdppVuQsFWTdaJuAS12lxMW%2B7wo7Mq9kCKwalGocw8%2BgKQ8JWjDCG22ZyZ%2FVHMspoXb%2Ft3gcyz2ecOq1y5DlmVMLavN%2FF27jbeb6w%2FVbVy%2FV%2FaVuBscORd6oXrxDm%2BnPaJ0ucl%2B%2FjGjRS1yezq358uvNCLFGf8D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)


***

# Front-end Architecture

## Overview

This section will go into detail about the structure of the front-end messaging tab, breaking down each folder and its files.


## /pages
The /pages folder contains the main files for the messaging tab. The core functionality is handled within Messages.js, which integrates key components like the contact list and chat screen.


### -Messages.js: 

This file is _**the main entry point**_ for the messaging interface. It handles authentication, WebSocket connections, contact selection, and responsive UI behavior.

Key Components & Logic: 

* Providers:
  * UserProvider wraps the app to provide authentication data.
  * WebSocketProvider manages real-time messaging.

* Event Handlers:
  * handleContactClick: Selects a contact.
  * handleBackToContacts: Resets selection.
  * handleContactListMessage: Updates messages.

* Components Used:
  * Pages (dashboard navigation)
  * ContactList (shows available contacts)
  * -ChatScreen (chat interface)


## /components
The /components folder contains the UI components that make up the messaging interface. These components are responsible for rendering and managing different parts of the chat system.


### -ContactList.jsx

* Key Imports:

  * useFetchContacts – Fetches the user's contacts and pending requests.
  * ContactItem – Renders each individual contact in the list.
  * WebSocketContext – Listens for new messages and updates the contact list in real time.

* Functionality:
  * WebSocket Integration: Updates contacts dynamically when new messages arrive.
  * Loops & Displays Contacts: Iterates through the contact list and renders each contact using ContactItem.
  * Handles Contact Selection: Calls handleContactClick(contactId, contactName) when a user selects a contact.
  * Sorting: Contacts are sorted based on the latest message timestamp to keep recent chats at the top.

### -ContactItem.js
This component is the foundation of each contact in the list. It defines how a contact appears and behaves by displaying the contact’s details.

### -ChatScreen.jsx

This component manages the chat interface, displaying messages and allowing users to send texts and attachments.

* Key Imports:

  * useFetchMessages – Fetches chat history.
  * useSendMessage – Handles sending messages.
  * useFetchBookingDetails – Retrieves booking info (This is going to be its own component soon).
  * ChatMessage – Renders individual messages.
  * WebSocketContext – Listens for real-time updates.

* Functionality:
  * Fetches & Displays Messages: Loads previous messages and listens for new ones via WebSocket.
  * Handles User Input: Allows text entry, Enter key submission, and file uploads.
  * Shows Contact & Booking Details: Displays guest info like name, stay dates, and guest count.
  * Real-Time Updates: Adds new messages to the list dynamically.

### ChatMessage.js

This component is the foundation of each message in the chat. It defines how a message appears by displaying the sender, timestamp, text, and any attached images.

### chatUploadAttachments.js
This Component is used for uploading attachments and being able to send it in a message.

* Key Imports:
  * useUploadUrl – Fetches the upload- and fileurl after dragging in an attachment.

* Functionality: 
  * When an attachment is dropped, it uses the function getUploadUrl to create an uploadurl.
  * Uploads the file using the uploadurl.
  * When the file has succesfully been uploaded to the bucket, it returns the fileurl.

## /hooks
The /hooks folder mostly contains custom hooks that interact with AWS Lambda functions.

### useAuth.js

This hook provides authentication details by retrieving the userId and token from the AuthContext. It ensures components can access the current user's authentication data easily.

### useFetchContacts.js

This hook retrieves the user's accepted and pending contacts. 

* Lambda functions used:

   * FetchContacts (fetches the list of contacts for the given user)
   * GetUserInfo (fetches detailed information about each contact)
   * General-Messaging-Production-Read-NewMessages (fetches the latest message for each contact)

* Functionality:

It first fetches the contacts using the **FetchContacts** Lambda function. For each contact, it retrieves additional details (such as the user's name) from **GetUserInfo**, and the latest message with the **General-Messaging-Production-Read-NewMessages** Lambda. 

It returns the contacts and pending contacts

### useFetchMessages.js

This hook is responsible for fetching the message history between the current user (userId) and a recipient (recipientId). It also allows adding new messages to the state.

* Lambda functions used:

  * **General-Messaging-Production-Read-MessagesHistory**(fetches the history of messages between the user and a recipient)

* Functionality:

  * fetchMessages: Fetches the message history from the backend Lambda function for a given recipient. It sorts the messages by the creation date in descending order and updates the messages state.

  * addNewMessage: Adds a new message to the messages state if it doesn't already exist in the list. This is used to update the chat with new incoming messages (e.g., from WebSocket connections).

### useFetchConnectionId.js

This hook is responsible for fetching the Connection Id of the selected contact.

* Lambda functions used: 
    * **General-Messaging-Production-Read-ConnectionId** (fetches the connectionId with the given userId)

* Functionality:

  * fetchConnectionId: Fetches the connectionId from the backend lambda function using a userId. Gives value to 'connectionId' using setConnectionId.

### useSendMessage.js

This hook is responsible for sending messages.

* Lambda functions used:
    * **General-Messaging-Production-Create-WebSocketMessage** (If connectionId has a value it sends the message to the websocket and the 'Chat-7b4aavvsdrgqvkodjms6gypac4-develop' Table, else if there is no connectionId it only sends it to the table.)

* Functionality: 
  * sendMessageHandler: Creates a channelId using userId and recipientId, creates the message array and sends the array using sendMessage(message)(which is imported from websocket.js)

### useFetchBookingDetails.js

This hook is responsible for fetching the booking details of the user.

* Lambda functions used:
    * **General-Messaging-Production-Read-GuestBookingDetails**

* Functionality: 
  * fetchBookingDetails: Fetches the booking details and formats start date and end date, gives bookingDetails value using setBookingDetails(data).

### useUpdateContactRequest.js

this hook is responsible for updating contact request by accepting or denying the request.

* Lambda functions used:
  * **General-Messaging-Production-Update-ContactRequests** (Updates the contact request using status and the contact Id)
 
* Functionality: 
  * updateContactRequest: Uses PUT method to update the status of the contact, using status and Id (which is the Id of the contact in the contactlist table)

### useUploadURL.js 

This hook is responsible for creating an uploadurl and a fileurl. 

* Lambda functions used:
  * **General-Messaging-Production-Create-UploadUrl**

* Functionality
  * getUploadUrl: Gives the filetype to the lambda function, and gets the uploadurl and fileurl. The uploadurl is used to upload the attachment to the bucket and the fileurl is put in the message array to display the file in the chat history.

## /context
The context folder is used for managing the authentication and the websocketconnection.

### AuthContext.js
This file gets the current user and gives the userId value to use within -Messages.js.

### WebSocketContext.js
This is file is to connect to the websocket.


***

# Back-end Architecture

## Overview

This section will go into detail about the structure of the back-end messaging tab, breaking down each Lambda Function, dynamodb Table, bucket and APIs.

## Lambda Functions

The default naming for functions that are related to messaging are General-Messaging-Production-(create, read, update or delete).

### FetchContacts and FetchContacts_Guest
  * Receives the userId of the user.
  * Querys the contacts of the given userId.
  * Sorts it between accepted contacts and pending contacts.
  * Returns accepted contacts and pending contacts in format of {accepted":[{"AccoId","Status", "hostId","ID", userId"}]}

### GetUserInfo
  * Receives userId of the recipient.
  * Uses cognito to fetch the user information.
  * Returns user information.

### General-Messaging-Production-Read-NewMessages
  * Receives userId and recipientId.
  * Querys for sent and received chats between userId and recipientId.
  * Checks latest message based on time.
  * Returns the latest message 

### General-Messaging-Production-Read-MessagesHistory
  * Receives userId and recipientID.
  * Querys sent and received chat between userId and recipientId.
  * Sorts message based on time.
  * Returns each message in an array.

### General-Messaging-Production-Read-ConnectionId
  * Receives userid of the recipient.
  * Querys connectionId from General-Messaging-Production-WebSocketConnections table
  * Returns connectionId (This is used to send messages over the websocket).

### General-Messaging-Production-Create-WebSocketMessage
  * Receives message array that contains "recipientConnectionId, text and/or fileUrls, recipientId, channelId, userId, fileUrls"
  * Puts message array in Table 'Chat-7b4aavvsdrgqvkodjms6gypac4-develop'
  * If the connectionId has a value it sends it over the websocket, else it 'returns Invalid recipient connection ID'

### General-Messaging-Production-Create-WebSocketConnection
  * Receives userId and connectionId(Which is automatically generated by API gateway).
  * adds connectedAt which is the timestamp.
  * Inserts it into 'General-Messaging-Production-WebSocketConnections'.

### General-Messaging-Production-Delete-WebSocketConnection
  * Receives connectionId
  * Deletes connection out of 'General-Messaging-Production-WebSocketConnections'
  

### General-Messaging-Production-Create-UploadUrl
  * Receives file type.
  * Sorts based on file type in which folder it is placed.
  * Creates the file key (which is later used to make the fileUrl).
  * Generates Upload url with s3.createPresignedPost.
  * Returns Fileurl and Uploadurl

### General-Messaging-Production-Read-GuestBookingDetails
  * Receives hostID and guestID
  * Fetches data out of booking table 
  * Return booking data

### General-Messaging-Production-Update-ContactRequests
  * Receives Status and contactId(Id of the contact between host and guest)
  * Updates data in 'ContactList' table.
  * Returns Status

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
