# Web reviews
Currently, the logic of the reviews has not been implemented yet but the component used in the review page for the guests and hosts is fully functional, it can retrieve reviews sent and received by the user.

In the table 'Reviews' from DynamoDB, there is an attribute named 'userIdFrom' which is the id of the user that sent the review, and there is another attribute 'itemIdTo' which is the id of the user who receives the review.

Additionally, the page where the user can create the review is also finished, but the only way to access it is via the URL since the page hasn't been linked yet. Example of the URL: /review?ID=2026b13c-b0ba-49e6-95f8-189725c41942&TYPE=GuestToHost&ACCOID=245ab180-5dd6-4101-8203-329181fdb7e2

This component is located at src -> components -> review -> ReviewPage.js

In the future: Establish a link between chat and review creation page