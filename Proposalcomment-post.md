**Service**: Post a new contribute in a proposal

**Method**: POST

**Address**: /proposals/PROPOSAL-ID/proposal_comments.json

**Description**: Post a new contribute in a proposal

**Data**:

* proposal_comment[content]: Hello world!

**Request Example**:

`curl -X POST 'http://www.airesis.eu/proposals/PROPOSAL_ID/proposal_comments.json?auth_token=AUTH_TOKEN'`
`--data "proposal_comment[content]=Hello world!"`

**Response Example**:

* empty response with:
  
  200 OK

* error with:

    {"error":true}