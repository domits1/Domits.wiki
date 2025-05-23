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


![Untitled Diagram](https://github.com/user-attachments/assets/df2fe5b9-19e1-49eb-a78d-b6c36512995f)

[Class diagram edit link](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22GRiWEWmqxBbGfWWARzwO%22%3E7V1pU%2BLa1v41VvV9q%2BzKyPARCdr0MSAKx8Yvt2ISY5jiJSAkv%2F591k4ChIQWWyG27q4%2Bp8mwp7WeNe4hJ3J9vLyYGk%2BPumfZoxNJsJYnsnYiSYpYLuEfuhNEd3CvEt1xpq4V3RPXN27c0I5vCvHduWvZfurFmeeNZu5T%2BqbpTSa2OUvdM6ZTb5F%2B7cEbpVt9Mhw7c%2BPGNEbZu7euNXuM7lak8vr%2BD9t1HpOWxVI1ejI2kpfjkfiPhuUtNm7JjRO5PvW8WfRrvKzbI6JeQpeo3PmOp6uOTe3JbJ8C6vN04s1d83J2EQ6XnbEzM%2BanohpV82yM5vGIQcmZYc4uXX%2F2feAv487PgoQi%2FsIdj4wJrs4e8OpN%2FETAtfnojqxLI%2FDm1CMf1QyTq7NHb%2BqGVPUIj0TcwOPpLGa4VEq9cUMl4zqnto93rpJhilu3dGOZevHS8GdJb7zRyHjy3XvWPyo4NqaOOznzZjNvHL9kjFxngt8m6rKnyZiiXokKrrNkjin%2FbE9n9nLjVkz2C9sb27NpgFfipxU1hkAsBHIC7sUaUZIS33vcRFMlFh8jRrGzqnvNaPyIef0avpczfD%2BRMFahHnEf7dVwVZtOjSCDAAx7xhg49YZ23Rt5oJs28SJIuKPR1i3%2FyTDdiXNpP9CwlPWd63ikdMsDOR9GTD4eXcuyJ8RRb2bMjPsVvJ48dzJjlFDP8BcEqwvf1RMVfarjWlxf4y%2B9Pp1hOOim4TLe2cDGwiZ8pLgMzp0tHt2ZfYNu0Z0FdBnhcTZOsJoFwe%2Bl6WVoJPqwtB8SZOFQQKjsAMLC123fZ9qRI%2BEISFCLRoK0CwnjTRyAhuAXB8LhgFApHAhZnyACwty3z%2B2Z%2BZjYiG%2B4MW1a%2F4mQ8TCfmDPXm3BsHA4bcC%2BLBkcpBxxbDB%2B5ESMZwxOvWczhkGX4j7YVX4yMe3t05fkuA5GsTaPRrDy0EQPEGRHLhX9ei2%2BPwf7RBm663lNcYRpIpQwiXmL64bio7MlF8WBc3OX%2BPRoTUDMW8PrINYffprbpPrmgAUk6l%2B3DoaJwD0Cs7goGmzN7jGCQx4JvjgVFaSsYVHKCQbGUw%2FbqoWLBJEGRUQYx8yPz3r4fUH6FK4B9FUB1b2jsjgVzgXA4256V%2F69u21%2FNxBwlnsvEw5l2aYc0Y6iWPf0We%2Bt5mT0uy%2B8Gg1Lhsixn2Gtbjp1YaJDw0XO8iTFqrO%2BCMXNgJBHa9TuXHhM8otjAns2CmMLGfOal6Wkv3dkvKg52RVf9uDL6rS03L4LkYmLVKFGPS8s1xt7E6j66k%2BjBuTvazarY9vrefGrae3APPoZj%2F5bNcQaECPVbJk%2FtkTFzn9NTBHksjIteEcA3fAChKnwXNv6oKY9Argjfq5t%2F0vVHw4ir3Mz3b7ciCmlPQ1W3wBZRLlNTnOpbvRaL5%2B7hyEq6IbmamonAj6jKNZpXtHwDwJWMnrtmGi7rpXK99ieOqlAtp7mqVrM6TTqmTpPVv0enYbwbheiyn9RHF%2Bti7OpoulBO5lBf1IXqQXTha3VLtbylw8pbk5yve%2F8wqigh6oYqqj8aM9%2Bc2vaEz6EeZA61JGfD5txsiaQcKm6Wd3na8cQZn0P9E19b3h8aH2UOtZSV%2FwgIE3uRmkS94ZNnB8ZC4TnUkrwDC3w%2B%2FbhIKHwaVd6FhGQaNTET3%2FgE6tFQUfwEqrxrmQVgcQM3P0YFB8URQbHvfOzhQJE3H%2FulM%2B9%2FwMVy0bPqpWxKKhJtw7JaK1fwW2o9VTStFgv7s4f6uaAfDiLFOwW7IBItvMgxAE9Tb%2Bz6NofFAQPI4p2C7Kqqnm%2FzTPa7pI4yOUE1mzo6KreTRPrfkMfeKx%2B9SnevLlZV%2FybZvZO1L2axE269mMVOdMHhZ%2FQq1dScXSWFuFKp%2Br0sKlJFjf5fSde%2FY0bvvdLTCbW20tO9p5FnWLXZzDAfx2ABX991kPVdpXJW2%2BQnqsVDJaqVXflJiHCSpTZ4Puo1TsZKpv6eLLWya7pizhRBbzriOzyOA4XCk9TKruXfpBA4EI4GhMLDUWVXMvJEKhljIsPk3qd%2F5r7dS9QET00eDyHF56sVvuHn7VwsfMOPsmsyKso71ayNQOBbKhuZ1gNc1g%2BIkuL9grwNABsoWUHE%2F8ZCB56iPBo2incVsruCeYry3RbbipWtHGW16BxlNmlkPhqzeHKC54oOkiuq5ixqzN89JB0qV6TuyhWlZi09vhnwVQpffbXCL3wzoLorXWSsvACOheNgYd89hYfDAo8B38zEHAfuuBtD1V1JP74x9IiyXC1clisZ9h5z8vlkY%2Bp5NRH9wiaq9KzyekdVUZuoEtP48vRznHV5v%2Bnnt61Py%2Fr0fMvk%2B26ZTPvz5WSxb2FbJktZy31r39945tAmwhGbeSz3HrxXtlivStlQ7shnfJayBv%2F0hO9Oe5PBX8nT3zPvX85q%2FS%2FuvL%2Beiftm5g%2FmvFfyMvOlEQ3acp%2Fx04nGvz1bQ%2F79SuFfTb1nF%2BYe977VvfEThHcy%2B0%2B2UOZ6FFV%2BnmqKq4xDoS3n8Jgjb2LctSwgPmV9haj0CaB8%2B8JhcZETOx4ZF7vmBy3X34YGh8QxICEW717smjDwN%2FayjLO74NOLDHIsGbt1P92%2Bw83Q0bBV%2BHqEcnYOIoleeNT6PhmLVNCq5Mw%2FKkIOx6WDBa3l3%2Byah6fBV6b%2Bieyv5OgtUWsuEA4n%2Brs2Svr2CG6GbcVnVHNIHAsSOdbgyJDY9V2CLUi0jLHNQXEcUOTMah4ZFHxq%2Bs1MzFtknsvFw6W38nKUO75HYK4UP6RmdUg5CT1PQxxF5vNizuMKfWVXzJmCC33BLglAfXLIo98cJcdBSeH%2BQoUfqvN2Lu5r4A9nGrI5gNSXCtffqRRgGtaTGlyyD4aJnDz0kSV71%2FzE9rG7HBJHShcU7xLk5Y0OMhvKUXQwFBXuMiSLeD7v4sgs8%2FZd9ZhMCr%2B46jHxzj%2FIqseq%2BNl5evAFr9K%2BrE%2BWnH0U1mcdfs7617E%2BOeT%2BZdZXPxbrs%2F7ALSwZX%2Bn8LvOG5cQC%2F%2BZrDOWjGu7sdBFn98HYrRbNbkkpdhfLn3wK6JWanbh8bozdEd34YY%2Bebcol5bCfrhPUWvaDMR%2BtQLKxACKzyOEN3kDy6a0XbYKUWI8PYhSk5ICLjwAbkcNmJ5s%2B1r6pVc9%2Fl0n2H40n%2BumO2UK3VfL3citXfB%2Bv8YmSyGeGOXQYwLK82E4fzwhuZ4b%2FRNutZe3BXRIoz1iDteQuQ4TlMtNT9%2F3rOTvhUfv%2Bf8mb1AQs04lciy6lc%2F%2FZOZHOloCrVL%2F60ZLugjPl%2FnY5N8Mn5f5iNDdCwTV%2BXAum5j1fypZsBaqsB%2BqzOTaf9e5Qbd9Uo%2FeCpmNfiP79RK82x4%2BC9aNWugyqKGHOrVCf38s%2FJ5dhc6FrtWdTvps03bOFOf43vPv1U7rrnYfmxb8D6%2Fzno3Uxer66%2Bal0b0fD2574dFdvOtZ4NLKEn8%2B2Jrh6vbZoak2x5daCVrfvNi8eR8at5Vn0bNCTUK9s3F4LRnI9UCqoU7i%2F6GGcnX%2BtbrNxrd6Pz2f3wnX9ql4VjF%2FX%2Fl1Xqdxd%2FDs2Q6VCo7m7PQ%2Bu5Z%2BPdxej0f2k4xi3HYyq4TZ%2FDIOrm%2Bbi5w1GqzWrzUFjodd7dH%2BJ%2B0uMboQeKHqXetpzrwbL0LqoLpoX1fHdpDVivWTvt4R7uTbrS1X%2FXkY9rh5cd5typ9dxL9EHU75%2BNutnz3fjO1Cos9FOppyoD6yL62GflbuUlk%2F3438fzaEV9G%2Bvn%2B5uVeFqsHhOxnZHdY9B6fqZd3c7mhg%2FqG6iJqgsjYbWhbO6vhuP%2FHv01%2Fr10%2F%2Bn3nr856b5jPEs%2Br%2BuvebF3dP9xQLtt9D2HWu%2FeYG6hsKyNejPWwNT1LWOcqk15NaNgj7WFF1rOp2wIeJabXd1oTVo%2BnrXES4HuDcYLtr12lIHUlpdJ2xrwwBllXZdkVFW1UPT0buNAO8KumZmnnXC4eJy0Fdbmi60NVavcjkwA10bhq2gJuHdoBU6YSs0JSrbqivLVleX9bDjtLom2gSSu8NlK1gsW2EP1%2Bj3oKk0GwuxFShimz1vyCir6q6i6t2a0NIcp6v1ZLS70EPc75poF%2F0eDIGDjtCun2ms7kEt1KO60Z8GjQ9j7yybmqniXWo3KjtoLC9Be53RH7ToNud6t7Nohc2tZ2ca7gt0jbpkVm%2B3MQfaA4Z4rSG1XEXSw6GCPqJsDWV7aivUQ6p3iz%2FReAZDAePDeKKyoMGCle2a4iXVqzkL3T0zmo0VfxV9wMoLKC%2B0wkbQCs50vB9eDmoyeCAkz%2FSwH6KfVDc0h4LxOEGrDjprzXlLM5f6gPi3%2Faw%2FBxZk9FFuUrkbhd4PWoy3HaKbANoKbKyBAr42JdSFZz2038RY8Kyhg5eNebvbAV06S%2FSHeAkcQJYYnlJ9ldAG6NhfMhoBh8AZjRF19kFr0jY1YIlony4HLIFWHYbfuBzRNilH2BHaN7nPUAd4v0E3tCFkMZamTRu4AK%2BoTSUa40ZfIWeMNpoj6tQm4W1gqm3NwfibwKBC%2BFiifjyrybpL2AFGgak28WNgov6eEmGK7tdQD%2BgbyQfw38Q4Ib9ak8ldi%2BGuprZc6hf1o0lyFaJfIqOnNpTYeNB%2FXetJwH1Uxk3G4QCXQ7Gp9QjfifxALodB6%2BZMT95FOdQN%2FnUbYlJ3Qnu0geervkgMPwN9TnKFclJc96IV8TIkmUNdoCXJJ5VpSDH%2Fl226r1FdkL2wJ6I%2FCqsPtIBsoc%2FDEPVJJONtTYfc6CvM0djbN1QnlYUOS8pqQ5SFvsOY4r6EbExaD%2B81Zcjaqo96yPANGvQE8B90jWmQjIt41O0sia5rGvcTWYN%2BcIQ1LVk96KcjA5sJzaL3tD71n%2FRX%2FG4jpDahH4G1mC7oo94lfawrNPY0Hdn7QVszw5z7xNtFO03fpU76GjIEXZnQV2E6CuNCf%2BbAN%2F415Zi%2BwF8vpm8N4zAhG32MIUNflewA%2BA95GKob9FWBDQVlqA1hk76EO7SDfvRCkr0N%2BpLcLZieTGGY6Eu4rEn4LYKPCYaj96HHYSsS3sb1k13uS%2B01hiWSgbZWQx9qwhrDfSb3kA08czYxzN6H7YCsmcEmjQnbeJ90JLMFUZk%2B6L0QWiRnwBnaAV8c9Lkf4Fpsk24MnXmrvmVX2D3SaU3oDQc4d0DPRQiakm4ViIY62YLQ9EmXUD9hW0OqB7TFNeRX62McHdiJPvirA7fMjojoP3Qy6hj0fOojaAr57zF8oX2Mu0F2QW7fsH5DR4PusCloN2hHcg09PkS7HWCjAznpCHqQ7n%2F6GWgRDueRrca43QX1XwZ%2F8F%2BHcJqy1ZAj2B%2F0M4RthHyQbgTflpGdZ3xRGT1guzrhVlnYFdAkJB5DR2IMihrpmyZoAV07QH80B36gvuW3pJ%2FB7i0j3Wii3qHfJn2tke2tBWQzSP7aWk%2BM%2BpSpFzYE9jMEFtyFAjwJTBdqTRl%2BC8p2SL%2BC%2FyR%2FDvpPtqcHuWF%2B2JLpTpSl8QAfJH8K%2Bi8m7eqkN7oNJS6rtMFn2IHt8aSebfthW%2FVu%2BWEO6c2A9FRkS8jeLGT0C3iFbDIbzvwvvDvE2IcS2gHuOhm%2FC%2F3EWPtoBzaiTjKX8rtiOYWO78KfgOwxXoe9mNdDYFcn3bRg9mlAOO8Q7yG%2FTL8EzPaGOvQ0sx%2FQU9CJIem7GsYLm9HtSC2GP9LPDTyDHWV6Db4kcA6%2BQIaJVkMBOBcjX7EGP0anPoUtojnZA0aLphrrS%2FB2uCAfFfK0iPQZ7g%2BGpGehIzvwqTsh6URGZ%2FAdOjPQA%2BI9tYuy8HGbxCfoYNh1%2BMs9P%2BIf8zVgX6DTXNh34jVofkntkH0IqY89wj35WgH5BHhOfYaegIyTXnG3ZSbS8fBp4D86zhYPYlvSJxkPVjxYl0V9oDPaB62cLTkGHYi%2FNcKRsOW%2FpJ%2FBH6Kxg0bk55HdAX3gS2mOBP%2BIsIv%2Bkz%2BI927istCV0L3kFwUkQ9Bn4Bf5vnrkN2vw1UmeBvQueN%2BtUX%2FhC5Lf3Ieu7TF5iuIRar9BZRWSEdgqJdJZ4Af8hXY36hPDFKOFsx3XpJ5l4xqqF34%2FcAObvh3XhKRz28wf6ifyhH73SG9jTP1EbmLfALgDFttZeYl9c51kRMnKC8Z1Q3YBsQfxKi0vKOuQTgZdwOeMvPQWRFNgHDTVya8FDlF%2FWAuYf%2B4C4yEwDd%2BE2VGME9ciq3dQI10CmjbCbQyknjUSrHVQF%2BkvyD3DZUckvdnVmM4VCfOwZeQTymSLKLYiWmzxg%2BIL4ASxB7MDTA%2BRHxjHr5tla3JUbxP8qEU%2BJYtNTJH5pwPyW4C1LnzzIPYpNR2yFflysCEK4hboPkckWrSZ7XXgO2fkjMUq0EdkIzLPmF4f9BZRXLwdn5IuMPEc9rO%2Bbbegt0gXhFRXMxNvbz4D3sm2giaIFUKql3wNiqcpdkliTOA9zgGgLNGa%2Box6%2BxL5ChTrtOuJb98h3UT6fjs%2BjcbT7TF9lI1PWRy1JP%2Ba9GBcN9mJuG4WF0NfdaK4uK6Q%2FpFaTEZ7zOcBP5QoLiY9Qv5yT4hjRdKfwDWz04Qh8I5lnags6Eq%2BQUci%2BQY25qRv4N%2BoMe8I19DlPYyX%2FFn4tugX6RzYyTnLPXQdplfID0GMTP4ca5f5TcAtyTDLl7gk0%2BjzgPWZ%2BIe%2B9kgGWDu6Bn%2BxSzaBfETYQPSRxX6QCRbDkD9N9dZZHgMxlBmNJ2D6lnQU6QOF1QtZi8qmY3zIO8UppFNX%2FKP4t70Vx6%2F5A14z%2FjA9g7HCJzn3nG63QX45fF3YwS75yv1INxHOb1gcLEX5IOg%2F8uHJbsMXJ50Wxbqky4bQOzrZbYnia9gqhXIX5C9cUp4M%2Fj%2F6pbK8U9gEPnW1GcXQIsUSsKloF74f2iCfM6qXxdTgfcenOBb2h2LeoBljl%2FE9ig%2FAix7F5nJcJ8rUpKhO8gkbFP8uIz1Cua2aQvmH1s2CsCcwH2TQUBjfiW6hAz%2B2BnknHMO3I3sX5UoC6m9bY7FBHANRvIX6WN2U%2F2GxhBz5GeR3wNbAN2TjIV8Cegh%2BAfF%2BEceGLMZAWfg7w0h%2Fkw3UyNeDPYNeYz6%2FS%2B06JGPULvS3Ax2ly3HeifQdaAr%2FgbVLdIQfAjvCypK%2BG%2BgUQ1FZigkoflFaJCMa6TtgaGAKsZ8BTCM%2Bi8fL9B1ktR3p5JD8G8iGHI13mNByqW%2FjguEKsV3Aciakm8ELGr9JcT7lrVC%2BGdkh0huE2ZD80iblIxj%2FdYqpIM8t6jP42mZ6AnHDgOS3SRgGdqjPVJZknfw1ivmYz8D0r87yT6bC9CvhjNGrCZkknU%2F5zZyyhAnytbRhXBa%2BvtZQWS60Sz5Qn7Cnxn0i3SO1WbxGfgxkHfaI6RQaT5f04JDiJ%2FJFqI1QZ7JNOTySGRaroF70odsLyZdk%2BVnohRbF%2FpH8hm0az8AhnRP7e8AJYr4oT8X8J7InS%2BZ7wdaDv%2BhzJEc6y5Mw34v5ksTTFovzWbwCeQXNoaci7DhkD%2BVIpzRY%2FMhysAyTqAc%2BNORFXvl0JPeR%2F0TYEVjswvhDZWsC9Yn5O4R9Fot24mek%2F%2FW43g7xOSRfsBv7cJRXhL3wSS9jzMAMdAazJeRrAdshfMubRaTTQx0y1CMaE51E0gtEJ9L%2FlGsGLeQo71ZjfqVOMbhGdoby1A4bazfKXUNW9QXFfOmy1K4Dn5v81SbFENTuAvJHdpbkU9VZHGCSrmBlYRcoNyJRu0wHkS8GfY92VSZD1I%2BQ2bAkXwGZQ0we2Qfis9KMco7Q%2B6SXKcdA9fRJXsRWUm%2FI5Il0FfMdIXugRZONh%2FUJPhzFJrhPGAemOgLl8JL8M%2BQasrhQQDeZ5QLhj4G3AekujJ3yDulnWnMR5VYbYSTTNeoTfAyM%2FQZtke6h2CkcKlF8SHlm8qNAw0GNYQLjUOP4T6HcDclYXC%2Bw1hdJ15AtYHlf2GDY8oD0IeVXaXYrig1rJIMkTxjrb%2FUM5cclFsd0Md7I7qrRXIMps3wY2VUW05kq4ZHsH8udh504TuuweYbILx0qDAfQ1%2B3IVwvItkG%2FBpSHJXuOeqBPyad1FhSHww4xH4ONCW2QP0N%2Bdov5CeQ3DOMcK%2FQ7%2BNKiGOKG%2FJoejZ%2BeLUjeqQ%2Fw3TH2zpLJb7cTz6n0wXfco7wk%2BbOkr%2BDPRvlfomNPptjv1j1rUQynU3wf9uN8J%2BEC%2FghkHvZPiXxy%2BFfMr6F8EPxUyDfLoYaU14Ht6%2FbVOGcJrMFnha3AGOaU02K%2BAj1j8mFSHgHPKM4ieXAiHQO92GZ4otiHcEtzJkMl8uGoTZ3ejXLBW7whGwq5W5COTXiDsjFvyF8iXMDPDrZ50xAIx6RjQXO0S%2FM8TYo5pTi%2Fq1IupkV1B3mYIf5QjEQ6mHzeNB%2FazI6aAvnPLP%2FH6OEocU6FcgrAG%2BIR4DWmI%2FhLdCQZaao0t0a5X%2Bgn8j%2Fo2TJqk3zhJsXEmT6Dx6AFy5kuGa0oz0G5vy7Lc6iUv2szWdRBK%2FIPGRaJPpGMAMOg75Ji1hfGmuIRxYD4Dcz1SScbTbdyIp1d1asTmtWkeeQrh2bg6e97rHWSxa1D%2BeWc7S6VnMVOlYMtdpKzu2Mde2JPjdFpdLCOO3FOn6aeNWff4zrdPOGTzmTCvSMelpKziq6Q81PedwmcVN46K0VKjuTbgIWcf6C3cjBgZPfBmiuW0wbpty1%2BfGE7Y7Qe5SOukHyfDSxruXvLsSm5mDjY5ztWK%2B6ykLCt2pu%2F0sAR8VpEJGeFF4iI7Er4%2BCwlDoYjg6GcPQ782GDIW8kYHaz3hNu0MvD0aXzqj9x4LWfpf3OPnqKXtBNPiLejr%2B4nB%2FHRztvT8r1iGM%2FPvjV1%2Fvc89KzB2C85AQitnFr2sz3yqI1vq3MY1if6Pe08z4%2B7KW9zU5ScT0%2FKuZ8fP9iRbpKcPbiJzt4QviUnQb7zHtsvr5iUvWHzG78lFySHw0j2sA6oFDguI26ojo%2BHPK%2FluHhQsqHN1DbdJxdj5Yg4PiLyXJcjIyLrunA%2FthgwrFIaBaIhmxNjbOdYODYWcvaCHhsL2QgXrLV709Gb9%2F9yPLwaDzmHuBzbl8yeCfrf%2F86CJ3tCJ8NyRBwbEckRbgVqiGxW1PWvbYP7DscPNYXCPUk5%2BxkTc2obPENeDCDkwp1JOXue4PzJ4oAoKhlVtEcpS2qG7fyciGOdE6HExH%2F5nAj1Y50TISeA5LD52LD5WEeVyUkE%2FRfBZgMp%2FRRQPjFski9ofRjYFHuw5R%2FB5utpG1lUPhhsJA6bvwA2wgfzbZJlRH8TbL6gkSoXZqTOp3e9xqM8GAz%2FqQmTh%2BCfyYNz%2BoFM1O%2BPaTwKc5LziD%2BITK96%2Fpeca5ecX%2Fc4mz357Cs%2B5%2FhrfL%2F%2FblqT76Y38b2R%2Fd1Y%2BP4M1DNxZ0zP8d8zSHh%2Bpt91bsr6bb%2F8b7N3Xr761ej%2BI%2FcufzR%2F3XU67d71L02u%2FaOU%2FtHKvUbpVr%2B%2B7N1QEy4qxj9VRX2QH0xFqapixSjL99UH3JAqpYp1r5RK5mlVKlVL4kNVvBfKUklQTEW6Lz%2FIVdOWbONBNL%2FTOXvvs8hLFNKLvORKNmNy3C0KanY69n3WFZ7WWWZ2vachXj3IFw9uLR5M5yPX0pb5jOzOrxK90f69A7DFUnkL2MmBrS99glhUDgftXR8bc2f2OPqWmDGdGkEGfTxRzIB5fLfqBRX1llWRueA73MREsg4vgz0M1xhHNlDw7gdkIzn8Phn8chZhHht%2Be%2FiHX%2BsLen%2FAxpyVk%2Fkm7HAWLLs%2B6qrX5QrjsymMyp5IO6DCyK68umhwpH06pIlids3GsaGW93XX94w4508jz7B60xEPNb9CqKkq2RxKvp1OsngHwHTed03zPmJJy5u7AeXlagyGtI2O76L7y7RueW%2FMfpx4NLtycg3IxnJmT3zmz3NUfh1UFh%2BmlvK%2B%2FZug8twb0Ud%2BfwtJDtHPDdF9Q%2FADQjTv3IUEov%2FYQRqfHH%2BfC395%2ByWPDcC8VB7PJH8R%2FOXs0Tw2%2FvImiL94Kvn1fMzZW3nkXHIpbzY0L0SNdlRdUbLBmdgWGDT7Fuma%2F6SVDXfGvpgyKhUexpayaep3yh3SntLTeImK%2F8P1Zx71l%2BcPP1%2F%2BsLp10FZZ3hfW6sHOAy3l5cRJGccHpfAg%2BNPo3ZUK%2B4uyh6W89DbBc%2FNkp99iVOC3dt%2FiAvu5BPYDJFZ3pft9cghiLye1BJJj8nNjsvhMajkvkRAbEdt9tq1cXHIcfi4cfoCMannXunAD%2BHk0ZlwxfilAFp9iLfMU%2FxfG376p4QPiT8rB39dO8f8BH3MOyztyir%2Bct5wiL8X%2Fv7k9Db69kM7niuaTKZrqngA9nKKp5nleXNG8Mh0oFr4vpZoN5a7aN3y7wKfTGZJUfNrgYFN%2BPXZS5GmdSGnOrm1YRR%2BA4JN%2BJ59u0k9affPptZN%2Bq0nvAyB716Qf%2BDyb%2B3zS7%2FNo3vJfOOlX3jXptz3Xx6H3uaBX%2FPRVedf0FYbr29aZZwU8dv1KkCx%2B9qqya%2FYqL0fL4fi54fgBJrEqebm%2Br51K%2BQM%2B7jv3c7hUSiW7v4inUj6lzth3m%2FoB06958zzvkkrR7JG9edZfffUxe55O%2BYzpFEFJp1NEaV9wC9LB0L1rM7G5AiNfSf2ZdPBKnf1FSZXqru3EPIz4enAsPtFS%2Fc3KI55o%2BYKQLD7RUs2b7%2BMa8mvC8QMkWqp5s3RfO9HyB3w8ZqIl93sWu4IDi0Wu3zZjBL4u7mvpmGMmZnKxmRcTcA3zSi7uezjBAVfF5U2YK5brx8qFq45PpzrKxScU8qbKD%2FL9Fp7T%2Fdw5XbmazukqOV9zPvK5unLyuSSe0%2F0qOri6N24%2FSk5XFnbtJ93n8BYOx88Fx8JzunIyw7ZLZ9pWbcYx%2BZUwWXhSd%2FVNXJ7U5XD8AEldWeApl3fgY%2BGr52Qhb%2F5S4fmWz6o5Cl9DJwvZ6Un%2BSbbPCLXCD7uVhdyPCr3bYbf1zRQKz%2BidfP6M3uoIthcNtnowiy3uyujxZMlfrmTX%2Buovyt2Ju5IlPDD9enAsPncn8l1db2dj4d9tlsVdq7xzD97iauRzqZHCv%2BYsi3lraLkaeWUEuO%2Bnkg%2BoR7LpLb459DOqDFE6YkpcKfuz4aBXGvQ781%2B%2FFu7geVg5zc5hn3neEOzW7JnhjvzvA395vIxAIeF%2FJrbfhI2y4n%2BGqzlh%2Bs6YvKKmQ3J174j8UIzfFQDdp9gfeSy19ziT%2FSMqlm0F8YKi2QsIu8XszfGw%2FA4WJ7d7u6ZpDdP0xmPPMsjspyBx8y6HQHFM7A5Ki8bEri2Cc98%2Bt2fmY9pOJMHNw3wSrxXlyDgQMipFI%2BOr7Yx6fxaK4hF3LeT3b%2FdXWSaWPU3EOc%2F745L8bjAo3PCLYoa9tuXYiUcPEj56jjcxRo31XTBmDowkQrt%2B59JjgkcUG9izWRBT2JjPvDQ9ATG4lIzblmuMvYnVfXQn0YNzd5QmO%2FXntV731B7BZXlOl8sjHisau7erF2KgrWu%2BohtrZ75aqn5XRGH1R0y59gmzzt%2BjNH5EvfujuoSt4MH35lPTjuv4XRfL6WhF3lZDiNsce5apiEFwxYY3oDIbnPR82%2Bea6D1C0W3mSjmLa46rg5RCdNDSnf2Ki9PvPv0G06IrbbnxSAuSiwnG%2B2v9Il32N5%2Bti7Grdbl31XeSEMnfye5cVLSK5a2KMaMYttMYYnULFPtqmPLWudyysp%2BGea2qLsviVofFF%2Fol5vZr1%2FslMX8cuer7ZfWIy6lHa3bWr0MFPOqeZdMb%2Fw8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)


## Sequence Diagram

![Sequence diagram Web messaging drawio (2)](https://github.com/user-attachments/assets/41d3a873-b5db-4669-8eae-78d788c0fbc0)

[Sequence diagram edit link](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sequence%20diagram%20Web%20messaging.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22YVmFtqAlZWMOuMCPK-ok%22%3E7R1Zc5s4%2BNd4pn1YD0Kcj4l77rTbzmZm%2B4xBsZlilAW5SffXrzCHjT75IkYIJ31IsQwf%2BLtPMcGz1dPHLHhYfqURSSamET1N8LuJaZqOafP%2FipXf5QrCPi5XFlkcVWvbhbv4P1ItGtXqOo5I3jqRUZqw%2BKG9GNI0JSFrrQVZRh%2Fbp93TpH3Xh2BBwMJdGCRw9UccsWW56pnudv0TiRfL%2Bs7I8ctvVkF9cvVL8mUQ0cedJfx%2BgmcZpaw8Wj3NSFJgr8ZLed2HPd82D5aRlJ1yAU7zP29%2FfHuP%2Fv6Qezhc%2FfP01frDrKjxK0jW1S%2Bunpb9rlGQ0XUakQKKMcG3j8uYkbuHICy%2BfeRU52tLtkr4J8QPK3AkY%2BRp74Oi5udzxiF0RVj2m59SXeBUCKtZpv78uMW%2FXSN1uYP7BtNBRfNFA3qLFn5QYeYMLCGApI9rkjOAKU7ih%2BJwvUpuQkYzjo8CEzFnpy%2FBnCTfaR6zmKb8lDlljK52TrhJ4kXxBaMCRumaJXFKZg2DG5dBMxLwbEI0YwmWnb6Q7BznRJJGN4VM808pTfnibRTkyw1rojbS2jybs4z%2BbOTXbPBHIiD8R7G3y4US9NRrGUkCFv9qg5fhrLrDdxrzG2%2BJ49ot4liWgPacrrOQVFftSv0RQAgJgFiQLQgDgDYkbH52d6q6r1TdEgM71tS3TR9xw4iw7aM2aUT9dSqNsWNPjWHJ7OlIZn77DQYPsac3JD%2FYtmDqkN2RBSAktfT3z6J%2FmAR5HoeHqK67KCPPaiO8q4LG9hFAPVOuZpQd0t1S%2BjMvniAM6YpGwcZlEcnJHQ%2FWJmBQeTAhpxDJJK7NKo6i4nKpDykj%2F%2FP8G3%2BPSOwwCJJxCO7NjTQvLSUtDaq7yGDctlGm19Wn8Y4A6ltkYND0JVjNowBQU3XohHFbmdiQ5T2lHG9JlUucLiabkP0%2BzlaVeuGP4ASrAiXl3%2BZjOs%2Brz0mhcKL4Fz9cFIc8JGJByDaxdRHom8b6oXiitARefZfERaRWXsx%2FxM71I9RpgjdvWhKdppbC9kuz%2FNgXaCC6Wif7bKI%2BVOyzIRhxvwtYMA9yMrgis1HbeA%2BuyGAcO8tIwEje0jVzwh4JKfRPlSAygjTifz9RSbZIe22DRQ%2FKHdyD6jHOvI%2BTZEaTImvHweB7LyRh2MSfO9%2FMPduyx5mAEO0HNrrqLusIoL51lyzgLG38Pd086JYjnH%2FXRY79NixJeFOgcTF%2Fwx%2BY39tAhlkeGG9LL6M6u3YS3ny%2BLwS78VrydRgSwtnm7Y5TUd5zrF6FmAjGEjGXJdx7E%2FP6Zs%2Bg7pasB6lLksLYXQkdBXWNJQGvo5SMsG5ySFtfg28opOGwWC05OcQVaSkC6lm%2F1pTaId1ftOXqxIXnswoi6CtqLyemkCzHktKXYoUHo6ibhKMqLZlxvzeOdKnI%2BhJ09VaP9SB3HlIsysoNpVAeeHC9yg2di4pDVxvcE8IA5RGr4BHLhARJaItEz%2FlyUqJhbwcWVYlM9cpUSW9tBx6MJMpo3eDuZBPHC2gbVaOHq1mjR20q9NLeQyllVwjJ7a4uo%2BtaU9uRS5eqKjB0%2BH%2BQeU7DnwTKkGrVg5r0lSY5RV9TL%2BZo00TZwjlYDgsWdmvTe3aUBUAZAqS%2BBUZDE42Q57bthSwfJBOU%2FiQFlhEPScoVJBJcgTE5wqd18vtcLvdtAEstk8Pg9tsDSTf5A5LnwWJTRGHBHNBU%2B0yCSKam9jpYhcSHRT1NehN83czvWHsWfX9IzeTXeHt2zyKEpFgvndC0qFxIxOYC4zTbC1qgLldyrZ%2Fg5RhfZJiCxbS7W1%2FU2IQtMKVsjgwYlVU5ho3dLdL6j3ujNO1NMCSWLKWktkvBgG69Np01CGtmh5uYa3SGGBnOoGrKMkQD2nlKCIBS3c9hnDD%2BpVxULKFQaJ6Y0%2B9xEtE4b6DqGqyxKfQCmv4zrLHY09YULpUxOgw7bjiJFpt4mC25gTDWOber%2FIkmzVhzTNPP0QhtMyCdbUMBUmxtoNd%2FR5LKGapQXrY4jA3bruBoYlnsoNYRkgwXXbm2coXZFIwvl7gDCda%2BdRV6cQ1cIJrAnYeUREsDIPVOPRNQ728OMya%2FNgnX2TIoHncZ54xWsj4qdcfjWncqCJtsHEZpyyOSzIY9U2RGNeMHuN7qmh0Ekggg9S4%2FsOp0ZfIjIFiWOFEsPRefJhuX9IAWBRHVJzeD%2BEcA9S48MJ7nwrPO0lp0EroYn8x4VnvLDlvmYltqRQYmBK6sfw3ZYsw%2BcAMb6nMMbXwdbNxGtN0wp%2BtGNhzS4D1sSDJadseJudOuMD69xRErNCrIPGVXqeKSDnldd3DpCC4tx3j3TKaY7mnIp0pQJONdmrSaIOD%2BDF3jqnlbL4txSo3LHLbZ00OXajeRgFItMC%2BujRF5luC6dd0swwRlfuXUg7HpB8LCpbAFxLZiU0IE29iMzncQaci169Tf%2FecC5Ypk44A9aleNdzIBjDu8LdJyT86TbNGg45OmYV%2Bq3wKCUt1vYWrY%2FMg92D2tcjsEdqUZSdH3vZy01HKo6Wg2x5l5FGdKh7MRllUNe9ybZda2uNezLwuUB9l4gdKNChA%2BL5C5tgw958m24samP6116fkRieBZyYD1vpclLFjWVa7J6PuPPLGDQpavx45SAXoNAq3OQaBYHwOQepcWGASC5HC5AWlGggIci1djzBd7guXBEstjqs0XY1mH8OumYMedCFvYYEAyzqu2yo97DEBfxC6OnphS6Fpw28r1Pki9K9TzSqlXaQ49f4pRRwKCLinV%2FexYUi5lNCMSkxjty8npr0RFe2hJJkEU28Oai14W4m1J4Vo14l9eV7Sosmwx39ZZXwFIfesr64UnMEzR%2BnTdb2obfO2D1DspYerirnoRhKAAw7E2HG7pfrBJFyvVf1rO6%2BrjjHd%2FrY0ISbVA6fg2UOQhYWNN2VsIJPQF8wIXrKBquP%2Boadh7XidyDE9iDu2CmgLiSZ%2F9AAvOaovb0IV564SarJ6F%2BRJ1w%2Fk0RpuS3XcEhKAU7wjYtLdppVuQsFWTdaJuAS12lxMW%2B7wo7Mq9kCKwalGocw8%2BgKQ8JWjDCG22ZyZ%2FVHMspoXb%2Ft3gcyz2ecOq1y5DlmVMLavN%2FF27jbeb6w%2FVbVy%2FV%2FaVuBscORd6oXrxDm%2BnPaJ0ucl%2B%2FjGjRS1yezq358uvNCLFGf8D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)


***

# Front-end Architecture

## Overview

This section will go into detail about the structure of the front-end messaging tab, breaking down each folder and its files.


## Pages folder
> The /pages folder contains the main files for the messaging tab. The core functionality is handled within Messages.js, which integrates key components like the contact list and chat screen.


### 1. Messages.js: 

This file is _**the main entry point**_ for the messaging interface. It handles authentication, WebSocket connections, contact selection, and responsive UI behavior.

_**Providers:**_
  * UserProvider wraps the app to provide authentication data.
  * WebSocketProvider manages real-time messaging.

**_Event Handlers:_**
  * handleContactClick: Selects a contact.
  * handleBackToContacts: Resets selection.
  * handleContactListMessage: Updates messages.

_**Components Used:**_
  * Pages (dashboard navigation)
  * ContactList (shows available contacts)
  * -ChatScreen (chat interface)


## Components folder
> The /components folder contains the UI components that make up the messaging interface. These components are responsible for rendering and managing different parts of the chat system.


### 1. ContactList.jsx

**__Key Imports:__**

  * useFetchContacts – Fetches the user's contacts and pending requests.
  * ContactItem – Renders each individual contact in the list.
  * WebSocketContext – Listens for new messages and updates the contact list in real time.

**_Functionality:_**
 * WebSocket Integration: Updates contacts dynamically when new messages arrive.
 * Loops & Displays Contacts: Iterates through the contact list and renders each contact using ContactItem.
 * Handles Contact Selection: Calls handleContactClick(contactId, contactName) when a user selects a contact.
 * Sorting: Contacts are sorted based on the latest message timestamp to keep recent chats at the top.

### 2. ChatScreen.jsx

This component manages the chat interface, displaying messages and allowing users to send texts and attachments.

**_Key Imports:_**

  * useFetchMessages – Fetches chat history.
  * useSendMessage – Handles sending messages.
  * useFetchBookingDetails – Retrieves booking info (This is going to be its own component soon).
  * ChatMessage – Renders individual messages.
  * WebSocketContext – Listens for real-time updates.

_**Functionality:**_
  * Fetches & Displays Messages: Loads previous messages and listens for new ones via WebSocket.
  * Handles User Input: Allows text entry, Enter key submission, and file uploads.
  * Shows Contact & Booking Details: Displays guest info like name, stay dates, and guest count.
  * Real-Time Updates: Adds new messages to the list dynamically.

### 3. chatUploadAttachments.js
This Component is used for uploading attachments and being able to send it in a message.

**_Key Imports:_**
  * useUploadUrl – Fetches the upload- and fileurl after dragging in an attachment.

_**Functionality:**_
  * When an attachment is dropped, it uses the function getUploadUrl to create an uploadurl.
  * Uploads the file using the uploadurl.
  * When the file has succesfully been uploaded to the bucket, it returns the fileurl.

### 4. ChatMessage.js

This component is the foundation of each message in the chat. It defines how a message appears by displaying the sender, timestamp, text, and any attached images.

### 5. ContactItem.js
This component is the foundation of each contact in the list. It defines how a contact appears and behaves by displaying the contact’s details.


### 6 BookingTab

**_Key Imports:_**
    * UseFetchBookingDetails - Custom hook to retrieve booking and accommodation details based on host and guest IDs


_**Functionality:**_
    * Fetches booking details based on the dashboard type.
    * Displays key booking information such as property details, check-in/out, guest count, and rules.
    * If the user is a host, also shows a detailed earnings breakdown including room rate, cleaning, and service fees.


## Hooks folder
> The /hooks folder mostly contains custom hooks that interact with AWS Lambda functions.

### 1. useAuth.js

This hook provides authentication details by retrieving the userId and token from the AuthContext. It ensures components can access the current user's authentication data easily.

### 2. useFetchContacts.js

This hook retrieves the user's accepted and pending contacts. 

_**Lambda functions used:**_

   * FetchContacts (fetches the list of contacts for the given user)
   * GetUserInfo (fetches detailed information about each contact)
   * General-Messaging-Production-Read-NewMessages (fetches the latest message for each contact)

**_Functionality:_**

*  It first fetches the contacts using the **FetchContacts** Lambda function. For each contact, it retrieves additional details (such as the user's name) from **GetUserInfo**, and the latest message with the **General-Messaging-Production-Read-NewMessages** Lambda. 

  * It returns the contacts and pending contacts

### 3. useFetchMessages.js

This hook is responsible for fetching the message history between the current user (userId) and a recipient (recipientId). It also allows adding new messages to the state.

**_Lambda functions used:_**

  * **General-Messaging-Production-Read-MessagesHistory**(fetches the history of messages between the user and a recipient)

**_Functionality:_**

  * fetchMessages: Fetches the message history from the backend Lambda function for a given recipient. It sorts the messages by the creation date in descending order and updates the messages state.

  * addNewMessage: Adds a new message to the messages state if it doesn't already exist in the list. This is used to update the chat with new incoming messages (e.g., from WebSocket connections).

### 4. useFetchConnectionId.js

This hook is responsible for fetching the Connection Id of the selected contact.

**_Lambda functions used:_**
    * **General-Messaging-Production-Read-ConnectionId** (fetches the connectionId with the given userId)

_**Functionality:**_

  * fetchConnectionId: Fetches the connectionId from the backend lambda function using a userId. Gives value to 'connectionId' using setConnectionId.

### 5. useSendMessage.js

This hook is responsible for sending messages.

_**Lambda functions used:**_

* **General-Messaging-Production-Create-WebSocketMessage** (If connectionId has a value it sends the message to the websocket and the 'Chat-7b4aavvsdrgqvkodjms6gypac4-develop' Table, else if there is no connectionId it only sends it to the table.)

_**Functionality:**_
  * sendMessageHandler: Creates a channelId using userId and recipientId, creates the message array and sends the array using sendMessage(message)(which is imported from websocket.js)

### 6. useFetchBookingDetails.js

This hook is responsible for fetching the booking details of the user.

_**Lambda functions used:**_

  * **General-Messaging-Production-Read-GuestBookingDetails**

_**Functionality:**_

  * fetchBookingDetails: Fetches the booking details and formats start date and end date, gives bookingDetails value using setBookingDetails(data).

### 7. useUpdateContactRequest.js

this hook is responsible for updating contact request by accepting or denying the request.

_**Lambda functions used:**_
  
* **General-Messaging-Production-Update-ContactRequests** (Updates the contact request using status and the contact Id)
 
_**Functionality:**_
  
* updateContactRequest: Uses PUT method to update the status of the contact, using status and Id (which is the Id of the contact in the contactlist table)

### 8. useUploadURL.js 

This hook is responsible for creating an uploadurl and a fileurl. 

**_Lambda functions used:_**
  * **General-Messaging-Production-Create-UploadUrl**

_**Functionality**_
  * getUploadUrl: Gives the filetype to the lambda function, and gets the uploadurl and fileurl. The uploadurl is used to upload the attachment to the bucket and the fileurl is put in the message array to display the file in the chat history.

### 9. useFetchBookingDetails.js

**_Lambda functions used:_**
    * **General-Messaging-Production-Read-GuestBookingDetails**
    * For guests **bookingEngine/listingDetails**
    * For Hosts **hostDashboard/single** but requires authorization token

_**Functionality**_
    * Fetches bookingDetails based on the guest and host
    * If the booking exists, then will fetch the property data
    * retrieves accommodation- and booking data


## Context folder
> The context folder is used for managing the authentication and the websocketconnection.

### AuthContext.js
This file gets the current user and gives the userId value to use within -Messages.js.

### WebSocketContext.js
This is file is to connect to the websocket.


***

# Back-end Architecture

## Overview

This section will go into detail about the structure of the back-end messaging tab, breaking down each Lambda Function, dynamodb Table, bucket and APIs.

## Lambda Functions

> The default naming for functions that are related to messaging are General-Messaging-Production-(create, read, update or delete).

### 1. FetchContacts and FetchContacts_Guest
  * Receives the userId of the user.
  * Querys the contacts of the given userId.
  * Sorts it between accepted contacts and pending contacts.
  * Returns accepted contacts and pending contacts in format of {accepted":[{"AccoId","Status", "hostId","ID", userId"}]}

### 2. GetUserInfo
  * Receives userId of the recipient.
  * Uses cognito to fetch the user information.
  * Returns user information.

### 3. General-Messaging-Production-Read-NewMessages
  * Receives userId and recipientId.
  * Querys for sent and received chats between userId and recipientId.
  * Checks latest message based on time.
  * Returns the latest message 

### 4. General-Messaging-Production-Read-MessagesHistory
  * Receives userId and recipientID.
  * Querys sent and received chat between userId and recipientId.
  * Sorts message based on time.
  * Returns each message in an array.

### 5. General-Messaging-Production-Read-ConnectionId
  * Receives userid of the recipient.
  * Querys connectionId from General-Messaging-Production-WebSocketConnections table
  * Returns connectionId (This is used to send messages over the websocket).

### 6. General-Messaging-Production-Create-WebSocketMessage
  * Receives message array that contains "recipientConnectionId, text and/or fileUrls, recipientId, channelId, userId, fileUrls"
  * Puts message array in Table 'Chat-7b4aavvsdrgqvkodjms6gypac4-develop'
  * If the connectionId has a value it sends it over the websocket, else it 'returns Invalid recipient connection ID'

### 7. General-Messaging-Production-Create-WebSocketConnection
  * Receives userId and connectionId(Which is automatically generated by API gateway).
  * adds connectedAt which is the timestamp.
  * Inserts it into 'General-Messaging-Production-WebSocketConnections'.

### 8. General-Messaging-Production-Delete-WebSocketConnection
  * Receives connectionId
  * Deletes connection out of 'General-Messaging-Production-WebSocketConnections'
  
### 9. General-Messaging-Production-Create-UploadUrl
  * Receives file type.
  * Sorts based on file type in which folder it is placed.
  * Creates the file key (which is later used to make the fileUrl).
  * Generates Upload url with s3.createPresignedPost.
  * Returns Fileurl and Uploadurl

### 10. General-Messaging-Production-Read-GuestBookingDetails
  * Receives hostID and guestID
  * Fetches data out of booking table 
  * Return booking data

### 11. General-Messaging-Production-Update-ContactRequests
  * Receives Status and contactId(Id of the contact between host and guest)
  * Updates data in 'ContactList' table.
  * Returns Status

## DynamoDB tables

* Contacts of hosts and guest are stored in the "**_ContactList_**" Table.
* Chat messages are stored in the "_**Chat-7b4aavvsdrgqvkodjms6gypac4-develop**_" Table.
* Users that are connected to the websocket (Websocket connections) are stored in the "_**General-Messaging-Production-WebSocketConnections**_" Table.
* And for the booking details it uses the "**_Booking_**" Table.

## API Gateway

### General-Messaging-Production-WebsocketAPI
* $connect (Uses General-Messaging-Production-Create-WebSocketConnection)
* $disconnect (Uses General-Messaging-Production-Delete-WebSocketConnection)
* $sendMessage(Uses General-Messaging-Production-Create-WebSocketMessage)

## S3
Web chat only has 1 bucket which is _**general-messaging-production-attachments**_


## Main JSX Structure

*      -chat-components
*          Pages Component
*          ContactList component
*          |   contact-list-toggle
*          |   contact-list
*          |        contact-item
*          -ChatScreen component
*          |   -chat-header
*          |   chat-screen
*          |       message
*          |   chat-input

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