This is our second progress update in the development of Khoj.

If you haven't read the first update, check it out [here](https://shubhamrasal.com/writing/khoj-progress-update).

In this update, we have focused on improving the UX, fixing issues that were reported in testing, and adding important features like clue progress sync across team members and persistent retries.

## 1. Neobrutalism UI Revamp

- We completely redesigned Khoj's user interface with a **neobrutalism** aesthetic. Although, this was not part of the deliverable, we wanted a more, playful and consistent UI.
- The [neobrutalism.dev](https://www.neobrutalism.dev/) library has been used to implement the styling. 
- Components have been re-written to respect the new styling - remove the custom made adhoc components, integrate pre-defined components from shadcn as much as possible, while keeping the overall skeleton similar. [PR](https://github.com/mittal-parth/Khoj/pull/146)


<table align="center">
  <thead>
    <tr>
      <th align="center">Before</th>
      <th align="center">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img width="200" alt="Hunts list before" src="https://github.com/Shubham-Rasal/portfolio3/blob/master/src/content/blog/khoj_hunt_states.png" />
      </td>
      <td align="center">
        <img width="200" alt="Hunts list" src="https://github.com/mittal-parth/Khoj/blob/main/images/hunts.png" />
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <sub><i>Hunts list</i></sub>
      </td>
    </tr>
  </tbody>
</table>

<table align="center">
  <thead>
    <tr>
      <th align="center">Before</th>
      <th align="center">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img width="200" alt="Team creation before" src="https://github.com/Shubham-Rasal/portfolio3/blob/master/src/content/blog/khoj_team_invite_qr.png" />
      </td>
      <td align="center">
        <img width="200" alt="Team invite code & QR" src="https://github.com/mittal-parth/Khoj/blob/main/images/create-team-invite-code.png" />
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <sub><i>Creating a team and inviting teammates</i></sub>
      </td>
    </tr>
  </tbody>
</table>

<table align="center">
  <thead>
    <tr>
      <th align="center">Before</th>
      <th align="center">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img width="200" alt="Hunt details before" src="https://github.com/Shubham-Rasal/portfolio3/blob/master/src/content/blog/khoj_creating_team.png" />
      </td>
      <td align="center">
        <img width="200" alt="Team details" src="https://github.com/mittal-parth/Khoj/blob/main/images/join-team.png" />
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <sub><i>Hunt details and joining a team</i></sub>
      </td>
    </tr>
  </tbody>
</table>

<table align="center">
  <thead>
    <tr>
      <th align="center">Before</th>
      <th align="center">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img width="200" alt="Clue before" src="https://github.com/Shubham-Rasal/portfolio3/blob/master/src/content/blog/khoj_solving_clue.png" />
      </td>
      <td align="center">
        <img width="200" alt="Clue" src="https://github.com/mittal-parth/Khoj/blob/main/images/clue.png" />
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <sub><i>Solving a clue</i></sub>
      </td>
    </tr>
  </tbody>
</table>

<table align="center">
  <thead>
    <tr>
      <th align="center">Before</th>
      <th align="center">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img width="200" alt="Hunt end before" src="https://github.com/Shubham-Rasal/portfolio3/blob/master/src/content/blog/khoj_hunt_completion.png" />
      </td>
      <td align="center">
        <img width="200" alt="Hunt end" src="https://github.com/mittal-parth/Khoj/blob/main/images/hunt-end.png" />
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <sub><i>Hunt completion</i></sub>
      </td>
    </tr>
  </tbody>
</table>

## 2. Tracking Clue Progress & Sync Middleware

### Problem 

- After the implementation of [team based gameplays](https://github.com/mittal-parth/Khoj/pull/63), we had one important pending issue from milestone 1 - maintaining the team's clue progress, sync it with other team members and prevent clue hoppping. [#67](https://github.com/mittal-parth/Khoj/issues/67)
- Previously, it was just UI tricks. When the user solves a clue, we rendered the next clue. If they completed, we moved to HuntEnd.
- But there was no tracking as such for this. If the user goes back to Hunts.tsx, they had to restart the hunt again from clue 1 which is not ideal. If one of the team members solved a clue, the other team member(s) would also have to solve them to move to the next clue - there was no sync.
- Clues are not managed on chain so if we had to update state on-chain, we would have to sign a transaction. But we needed a gasless way of doing this as _trying to solve a clue_ should _not_ involve any transaction signing - that is bad UX.
- We also needed to prevent "clue hopping" - accessing clues out of sequence by simply altering the URL.

### Solution

#### Part 1: Track Progress
TLDR: [Sign Protocol](https://docs.sign.global/) Attestations

- Whenever a user solves a clue correctly, we create an attestation on their behalf. The [schema of the attestation](https://github.com/mittal-parth/Khoj/blob/main/backend/src/services/sign-protocol.js#L52-L65) is as follows:

  ```js
  // Schema definition for clue solving attestations (when a clue is successfully solved)
  const CLUE_SCHEMA = {
    name: "Khoj Clue Solve",
    description: "Attestation for when a team solves a clue in a Khoj hunt",
    data: [
      { name: "teamIdentifier", type: "string" }, // Team number for teams and user wallet address for solo players
      { name: "huntId", type: "uint256" },
      { name: "clueIndex", type: "uint256" }, // 1-based indexing
      { name: "teamLeaderAddress", type: "address" },
      { name: "solverAddress", type: "address" }, // exactly which team member solved the clue
      { name: "timeTaken", type: "uint256" }, // Time taken to solve in seconds
      { name: "attemptCount", type: "uint256" }, // how many attempts did they take to solve the clue
      { name: "chainId", type: "uint256" },
    ],
  };
  ```
  
- The attestation is created using a pre-funded wallet of ours. This is for 2 reasons:
  1. UX. Users don't need to sign a transaction or pay for gas.
  2. We honor only those attestations that come from our wallet. This will prevent anyone from attesting with the same schema (publicly visible on Sign Explorer) and messing around with the progress.
- We use [_hybrid attestations_](https://docs.sign.global/for-builders/advanced-topics/hybrid-attestations) with only the metadata onchain and data on IPFS / Arweave, for fast retrievals. 
- For users who are not in any team (for both teams disabled and teams enabled hunts), we use their wallet address as the `teamIdentifier`. Rest of the logic remains the same.

[Example attestations](https://scan.sign.global/schema/SPS_0JP2VCl6kNmPRu3eD54oK)

#### Part 2: Progress Sync Middleware

- Now that we had our source of truth for clue progress ready, we could query attestations and sync the team members. 
- Sign allows to query based on a given _index_, like a _where_ clause. This was the main reason as to why we migrated from [True Network](https://truenetwork.io/) attestations - they currently do not allow querying attestations with clauses / indices.
  ```js
      // Query attestations using the schema ID and indexing value pattern    
    const result = await indexService.queryAttestationList({
      schemaId,
      page: 1,
      mode: 'offchain',
      // this is important as we should not respect any other attestations made even for the same schema by other users
      registrant: process.env.SIGN_WALLET_PUBLIC_ADDRESS,
      indexingValue: getIndexingValue(huntId, chainId, contractAddress)
    });
  ```
- The index here looks like: `khoj-chain-${chainId}-hunt-${huntId}-{contractAddress}` giving all attestations for a given hunt.
  - The chainID is added to prevent attestations from interfering with hunts on different chains.
  - contractAddress contains the last three letters of the contract to prevent interference across contract deployments on the same chain.

- We implemented a _progress sync middleware_ that:

  1. Validates clue access before allowing verification
  2. Syncs progress across team members automatically
  3. Redirects users to the correct clue if they're out of sync

- This middleware runs:
  - Before verification - prevents solving wrong clues
  - On clue page load - syncs progress automatically
  - On manual sync - "Sync Progress" button for teams


## 3. Leaderboard

- Having implemented a source of truth for clue progress, we were in a position to _display_ this progress across teams to add to the excitement of the game.
- Using attestations was taken as a design choice, while keeping a leaderboard in mind.
  - A leaderboard needs fast updation and querying.
  - But we didn't want to introduce a centralized DB.
  - With hybrid attestations, we were able to achieve both of the above.

### Ranking Algorithm

- The leaderboard uses a two-tier ranking system:

  1. **Primary**: Most clues solved (descending)
  2. **Secondary**: Combined score (ascending)
     - `const combinedScore = team.totalTimeTaken + (retries * 5);`
     - Lower score ranks higher

- It is queryable via `/leaderboard/:huntId` endpoint, which fetches all attestations for a hunt using indexed queries.
- We tested this for a hunt with 20 users playing at once and there were no glitches.


<table align="center">
  <tbody>
    <tr>
      <td align="center">
        <img width="200" alt="Leaderboard" src="https://github.com/user-attachments/assets/76102819-b7bf-4f09-92b8-640119a8ecd3" />
      </td>
    </tr>
    <tr>
      <td align="center">
        <sub><i>Leaderboard</i></sub>
      </td>
    </tr>
  </tbody>
</table>


## 4. Team Wise Huddles

- Previously, video chat rooms were created per user, which meant team members couldn't easily join the same room. We refactored this to create **one room per team per hunt**.
- The backend now maintains a mapping of `huntId_teamId` to Huddle room IDs:
- The frontend stores the room configuration in localStorage, so team members can rejoin the same room across sessions. Solo users don't get huddle access, keeping the feature team-focused.

## 5. Persistent Retry Tracking

### Problem
- This is an issue that we encountered during a pilot hunt. 
- Previously, retry attempts were tracked only in the browser's local state. 
- If a user went back to the hunts page and resumed, their attempt count would reset. Similarly, retries were not synced across team members, meaning each individual had their own counter.
- We needed persistent retry tracking across sessions and teams.

### Solution: Good old Sign Protocol

- We created a second Sign Protocol schema specifically for tracking attempts:

  ```javascript
  const CLUE_RETRY_SCHEMA = {
    name: "Khoj Clue Retry Schema",
    description: "Attestation for when a team attempts to solve a clue",
    data: [
      { name: "teamIdentifier", type: "string" },
      { name: "huntId", type: "uint256" },
      { name: "clueIndex", type: "uint256" },
      { name: "solverAddress", type: "address" },
      { name: "attemptCount", type: "uint256" },
      { name: "chainId", type: "uint256" },
    ],
  };
  ```

  1. On each attempt: Create a retry attestation with the current attempt count
  2. On clue load: Query all retry attestations for that clue/team
  3. Calculate remaining: `MAX_ATTEMPTS - attemptCount`

- Attestations automatically come with a `timeStamp` field. This now allowed us to accurately capture the time taken to solve a clue and add it to the solve clue attestation.

- We also track the starting of the hunt with a special attestation with `clueIndex: 0, attemptCount: 0`, allowing us to measure the time taken to solve the first clue.

- The retry tracking integrates with progress sync - when a team member syncs progress, their retry attempts are also synced automatically.

## 6. Bug Fixes & Miscellaneous Improvements

- **SPA Route Handling**: Fixed 404 errors on page refresh by configuring Netlify redirects to serve `index.html` for all routes, enabling proper client-side routing. [#161](https://github.com/mittal-parth/Khoj/pull/161)

- **Dependency version upgrades**: Upgraded almost all our libraries and packages, some major version upgrades with breaking changes:
  - React, React DOM 18.x -> 19.x
  - Tailwind 3.x-> 4.x
  - Vite 5.x -> 7.x
  - React Router 7.0.2 -> 7.9.4
  - Thirdweb 5.102.6 -> 5.109.1
  - viem 2.31.0 -> 2.38.3
  - wagmi 2.13.4 -> 2.18.1
  - and many others in [#142](https://github.com/mittal-parth/Khoj/pull/142)
 

- **Network Configuration**: Enhanced network switching to use Thirdweb wallet exclusively, simplifying the architecture and improving UX. [#131](https://github.com/mittal-parth/Khoj/pull/131)

- **Testing Infrastructure**: Introduced comprehensive Jest testing for backend services, particularly for leaderboard calculation logic. [#120](https://github.com/mittal-parth/Khoj/pull/120/files#diff-180cfd85ad59a2355e01b56f2737eeab28616601c6fa7349ce8a12969126b2fd)

- **Documentation**:
  - Updated architecture diagrams to include Sign Protocol. [🔗](https://github.com/mittal-parth/Khoj/blob/main/images/main-diagram.png)
  - Created a detailed environment variable setup guide: [🔗](https://github.com/mittal-parth/Khoj/wiki/How-to-obtain-env-variables-%F0%9F%A7%B0)
  - Added screenshots showcasing the new neobrutalism UI. [🔗](https://github.com/mittal-parth/Khoj?tab=readme-ov-file#screenshots)

- **UX Polish**: Added cyclic loading states during hunt start as it takes a while. Disabled team creation during hunt start to prevent race conditions. [#169](https://github.com/mittal-parth/Khoj/pull/169)


## What's Next

We're continuing to refine the user experience based on feedback from pilot hunts. Key areas of focus:

- Implement reward distribution logic
- Exploring alternatives to Lit Protocol (reliability concerns)
- Building out the landing page and marketing materials
- Image based hunts that can be played in multi-floor, smaller spaces
- Conduct hunts and build a user base

---

**Live app**: [playkhoj.com](https://playkhoj.com)  
**GitHub**: [github.com/mittal-parth/Khoj](https://github.com/mittal-parth/Khoj)

That's the progress so far 🚀. If you'd like to try Khoj or give feedback, hop into a hunt and let us know your thoughts!

