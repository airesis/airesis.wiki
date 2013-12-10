**Service**: List a summary of proposals in a group

**Method**: GET

**Address**: /groups/GROUP_ID/proposals.json

**Description**: Retrieve the number of proposals in each state and the state id

**Example**:

    {"debate": {
      "id": 1,
      "count": 579
    },
    "votation": {
      "id": 2,
      "count": 57
    },
    "voted": {
      "id": 3,
      "count": 72
    },
    "revision": {
      "id": 4,
      "count": 29
    }
    }