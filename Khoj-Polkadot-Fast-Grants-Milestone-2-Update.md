This is our second progress update in the development of Khoj.

If you haven't read the first update, check it out [here](https://shubhamrasal.com/writing/khoj-progress-update).

In this update, we have focused on improving the UX, fixing issues that were reported in testing, and adding important features like clue progress sync across team members and persistent retries.

## Neobrutalism UI Revamp

- We completely redesigned Khoj's user interface with a **neobrutalism** aesthetic. Although, this was not part of the deliverable, we wanted a more , playful and consistent UI.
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

## Clue Sync Middleware

After the implementation of [team based gameplays](https://github.com/mittal-parth/Khoj/pull/63), we had one important pending issue from milestone 1 - syncing of the progress across team members.

A critical issue emerged during testing: team members could get out of sync, with some seeing solved clues while others didn't. We also needed to prevent "clue hopping" - accessing clues out of sequence.

### The Problem

- Team member A solves clue 2
- Team member B refreshes but still sees clue 1
- Team member C tries to jump directly to clue 3

### The Solution

We implemented a **progress sync middleware** that:

1. Validates clue access before allowing verification
2. Syncs progress across team members automatically
3. Redirects users to the correct clue if they're out of sync

The middleware runs:
- Before verification - prevents solving wrong clues
- On clue page load - syncs progress automatically
- On manual sync - "Sync Progress" button for teams

Progress is fetched from Sign Protocol attestations, ensuring a single source of truth. The backend endpoint `/progress/:huntId/:teamIdentifier` queries all solve attestations and returns the latest solved clue index.

## Leaderboard using Sign Protocol

One of the most requested features was a **live leaderboard** showing team progress during hunts. We implemented this using Sign Protocol attestations for a decentralized, tamper-proof solution.

### Architecture

When a team solves a clue, we create an attestation on their behalf using a pre-funded wallet. This approach:
- **No user signatures required** - seamless UX
- **Tamper-proof** - only attestations from our wallet are honored
- **Fast retrieval** - off-chain storage with efficient indexing

### Attestation Schema

```javascript
const CLUE_SCHEMA = {
  name: "Khoj Clue Solve",
  description: "Attestation for when a team solves a clue in a Khoj hunt",
  data: [
    { name: "teamIdentifier", type: "string" },
    { name: "huntId", type: "uint256" },
    { name: "clueIndex", type: "uint256" },
    { name: "teamLeaderAddress", type: "address" },
    { name: "solverAddress", type: "address" },
    { name: "timeTaken", type: "uint256" },
    { name: "attemptCount", type: "uint256" },
    { name: "chainId", type: "uint256" },
  ],
};
```

### Ranking Algorithm

The leaderboard uses a two-tier ranking system:

1. **Primary**: Most clues solved (descending)
2. **Secondary**: Combined score (ascending)
   - `Score = (totalTime / 60) + (totalAttempts × 5)`
   - Optimized for 5-15 minute clue solving times
   - Lower score ranks higher

```javascript
// Calculate combined score
const retries = team.totalAttempts - cluesCompleted;
const combinedScore = team.totalTimeTaken + (retries * 5);

// Sort: Primary by clues (desc), Secondary by score (asc)
leaderboard.sort((a, b) => {
  if (a.cluesCompleted !== b.cluesCompleted) {
    return b.cluesCompleted - a.cluesCompleted;
  }
  return a.combinedScore - b.combinedScore;
});
```

The leaderboard is queryable via `/leaderboard/:huntId` endpoint, which fetches all attestations for a hunt using indexed queries. Solo users (not in teams) use their wallet address as the `teamIdentifier`, ensuring fair competition for all participants.


## Team Wise Huddles

Previously, video chat rooms were created per user, which meant team members couldn't easily join the same room. We refactored this to create **one room per team per hunt**.

### Implementation

The backend now maintains a mapping of `huntId_teamId` to Huddle room IDs:

The frontend stores the room configuration in localStorage, so team members can rejoin the same room across sessions. Solo users don't get huddle access, keeping the feature team-focused.

## Persistent Retry Tracking

Previously, retry attempts were tracked only in the browser's local state. If a user refreshed or switched devices, their attempt count would reset. We needed **persistent retry tracking** across sessions and devices.

### Solution: Dual Attestation System

We created a second Sign Protocol schema specifically for tracking attempts:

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

### How It Works

1. **On each attempt**: Create a retry attestation with the current attempt count
2. **On clue load**: Query all retry attestations for that clue/team
3. **Calculate remaining**: `MAX_ATTEMPTS (3) - attemptCount`

```javascript
// Create attestation on each attempt
await attestClueAttempt(
  teamIdentifier,
  huntId,
  clueIndex,
  solverAddress,
  attemptCount, // 1, 2, or 3
  chainId,
  contractAddress
);

// Query attempts when loading clue
const retryAttestations = await queryRetryAttemptsForClue(
  huntId,
  clueIndex,
  teamIdentifier,
  chainId,
  contractAddress
);

// Calculate remaining attempts
const attemptCount = Math.max(...retryAttestations.map(a => parseInt(a.data.attemptCount)));
const remaining = MAX_ATTEMPTS - attemptCount;
```

We also track **hunt start** with `clueIndex: 0, attemptCount: 0`, allowing us to measure total hunt time accurately.

The retry tracking integrates seamlessly with progress sync - when a team member syncs progress, their retry attempts are also synced automatically.

## Bug Fixes & Miscellaneous Improvements

### SPA Route Handling

Fixed 404 errors on page refresh by configuring Netlify redirects to serve `index.html` for all routes, enabling proper client-side routing.

### Network Configuration

Enhanced network switching to use Thirdweb wallet exclusively, simplifying the architecture and improving reliability. Added support for dynamic chain configuration.

### Testing Infrastructure

Introduced comprehensive Jest testing for backend services, particularly for leaderboard calculation logic. This ensures ranking algorithms work correctly across edge cases.

### Documentation

- Updated architecture diagrams to include Sign Protocol. [🔗](https://github.com/mittal-parth/Khoj/blob/main/images/main-diagram.png)
- Created a detailed environment variable setup guide: [🔗](https://github.com/mittal-parth/Khoj/wiki/How-to-obtain-env-variables-%F0%9F%A7%B0)
- Added screenshots showcasing the new neobrutalism UI. [🔗](https://github.com/mittal-parth/Khoj?tab=readme-ov-file#screenshots)

### UX Polish

- Added cyclic loading states during hunt start
- Disabled team creation during hunt start to prevent race conditions

## What's Next

We're continuing to refine the user experience based on feedback from pilot hunts. Key areas of focus:

- Expanding test coverage for edge cases
- Implement reward distribution logic
- Exploring alternatives to Lit Protocol (reliability concerns)
- Building out the landing page and marketing materials
- Image based hunts that can be played in multi-floor, smaller spaces

---

**Live app**: [playkhoj.com](https://playkhoj.com)  
**GitHub**: [github.com/mittal-parth/Khoj](https://github.com/mittal-parth/Khoj)

That's the progress so far 🚀. If you'd like to try Khoj or give feedback, hop into a hunt and let us know your thoughts!

