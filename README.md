# ProofGate — Decentralized AI Evidence Verification

ProofGate is a GenLayer Intelligent Contract that verifies factual claims using external web evidence and AI-powered validator consensus.

Users submit a claim with supporting evidence URLs. The contract analyzes the evidence and returns one of three verdicts:

- SUPPORTED
- REFUTED
- INCONCLUSIVE

Validators independently verify the evidence and compare the results before the final decision is stored.

## Features

- Claim and evidence URL submission
- Input validation
- External web evidence analysis
- AI-powered evaluation
- Custom validator consensus
- Confidence scoring
- Structured verdicts
- On-chain result storage
- Error handling and access control

## How It Works

1. A user submits a claim and evidence URLs.
2. The contract retrieves and analyzes the evidence.
3. AI generates a verdict, confidence score, and summary.
4. Validators independently verify the result.
5. After consensus, the final result is stored.

## Possible Use Cases

- Fact checking
- DAO proposal verification
- Grant milestone validation
- Dispute resolution
- Insurance claim evidence review
- Content verification

## Project Structure

```text
contracts/
└── ProofGate.py

tests/
└── test_proof_gate.py
