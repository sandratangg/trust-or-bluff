# Trust or Bluff

## Summary

**Trust or Bluff** is a high-stakes card game inspired by the anime *Kakegurui*. In this intense battle, players must navigate a delicate balance between honesty and deception, using their single precious bluff at the perfect moment. Every card played adds to a shared total, and one wrong move could push you over the edge—literally. Will you trust your opponent's claim, or call their bluff and risk the consequences?

This is not just a game of cards; it's a game of reading your opponent, managing risk, and knowing when to deceive and when to play it straight. The AI learns from your behavior—adapting its strategy to counter your playstyle over multiple rounds.

## Overview

Trust or Bluff is a card game where players try to keep a running total below 10 by playing cards with values 0 to 3. Each player can bluff once per game by playing a card face-down and claiming its value. The opponent must decide to trust or call the bluff. The AI opponent adapts to your style.

### Game Setup

- **Players:** 2 (Human vs AI)
- **Deck:** 16 cards total, with values ranging from 0 to 3 (four cards of each value)
- **Starting Hand:** Each player starts with 4 cards
- **Draw Pile:** Remaining 8 cards form the draw pile
- **Goal:** Avoid pushing the total above 9
- **Bluff Mechanic:** Each player can bluff once per game initially (can earn more)
- **Card Play:** Face-up (honest play) or face-down (if bluffing)

## How to Play

### Game Flow

1. **Coin Flip** decides who starts; players then alternate turns
2. **On Your Turn:** Place one card in the center (face-up or face-down if bluffing)
3. **Running Total:** The card's value is added to a running total
4. **Bluffing:** If you bluff, you declare the true or fake value of the card
5. **Decision Time:** The opponent decides to **trust** or **call bluff** when a face-down card is played
6. **Revelation:** The card is revealed immediately after the decision
7. **Game End:** The game ends immediately when the total exceeds 9. The player who caused the total to exceed 9 **loses**

### Out of Cards?

If players run out of cards before the game total reaches 9, then each player draws one additional card from the deck and continues the game.

## Bluffing Rules

### Earning Extra Bluffs

Each player can bluff once per game initially. Players can earn extra bluffs by:
- **Correctly trusting** the opponent's honest play (when opponent plays face-down and tells the truth)
- **Successfully bluffing** and not being caught (opponent trusts your lie)

### Trust or Bluff Decision Outcomes

#### If the opponent says **TRUST:**
- **If the card's value matches the claim:** The opponent gains an extra bluff opportunity
- **If it doesn't match (successful bluff):** The bluffer chooses to either:
  - **KEEP** the card's value added to the total, OR
  - **LOSE** the card's value from the total

#### If the opponent says **BLUFF:**
- **If the claim is true (honest play):** 
  - **For 0-value cards:** The honest player chooses to **KEEP** (add to total) or **STEAL** (add the card back into their hand)
  - **For other cards:** The honest player chooses to **KEEP** or **LOSE** the card's value from the total
- **If the claim is false (caught bluff):** 
  - **For 0-value cards:** The opponent (who caught the bluff) chooses to **KEEP** (add to total) or **STEAL** (add the card to their own hand)
  - **For other cards:** The opponent chooses to **KEEP** or **LOSE** the card's value from the total

## Strategy Tips

- **Timing is Everything:** Your single bluff can turn the tide of the game—use it wisely
- **Read the Situation:** When the total is high, low cards become more valuable
- **The Power of Zero:** 0-value cards have special STEAL potential when bluffs are called—you can reclaim them or steal them from your opponent!
- **Psychological Warfare:** The AI learns from your patterns—mix up your strategy to stay unpredictable
- **Risk Management:** Sometimes it's worth trusting a suspicious claim to avoid the consequences of being wrong
- **Earn More Bluffs:** Playing honestly when expected can reward you with extra bluff opportunities
- **Zero Bluff Strategy:** Claiming a 0 is risky—if you're caught lying, your opponent can steal that valuable card!

## The Adaptive AI

The AI opponent doesn't just play randomly—it **learns and adapts** to your playstyle:

- **Tracks Your Bluffing Patterns:** How often do you bluff? When do you bluff?
- **Analyzes Risk Behavior:** Do you play it safe or take chances?
- **Adapts Its Strategy:** If you bluff frequently, the AI becomes more suspicious
- **Contextual Decision Making:** The AI considers the current total, remaining cards, and your history when deciding whether to trust or call your bluff

The more you play, the smarter the AI becomes. Can you outsmart an opponent that's constantly learning from your every move?

## Victory Conditions

- **You Win:** If the AI causes the total to exceed 9
- **AI Wins:** If you cause the total to exceed 9

Remember: In Trust or Bluff, every card matters, every decision counts, and one perfectly timed bluff can mean the difference between victory and defeat.

---

*Will you play it straight, or will you bluff your way to victory?*
