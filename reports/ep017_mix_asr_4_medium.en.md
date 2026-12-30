# ASR check (medium.en)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a0 | OK 1.00 |  | Bank of Maharashtra has been around since 1935. Its head office is in Pune and it's owned by the Indian state. |
| a1 | OK 1.00 |  | Big companies and government departments don't pay people one at a time. They upload a whole list and the bank sends it. |
| a2 | BAD 0.84 | maha pay → mahapay | At Bank of Maharashtra, that service is called MahaPay. |
| a3 | OK 1.00 |  | And because a single upload can move millions, it's protected like a door with two keys. |
| a4 | OK 1.00 |  | The first key is a person called the maker. The maker prepares the payment. |
| a5 | OK 1.00 |  | The second key is a different person, the checker. The checker approves it. |
| a6 | OK 1.00 |  | One person can never do both. That's the whole point. |
| a7 | OK 1.00 |  | And on top of that, a one-time password sent to the customer's own phone before anything leaves. |
| a8 | OK 1.00 |  | Two people and a code. For years that was enough. |
| b1 | BAD 0.73 | the fourteenth of → 14; unauthorised → unauthorized | On Monday, 14 December, the first unauthorized payment went out. |
| b2 | OK 1.00 |  | Police say, the attackers had got inside the bank's own systems. |
| b3 | OK 1.00 |  | Not into a customer's phone. Not into a customer's laptop. Into the bank. |
| b4 | OK 1.00 |  | According to the preliminary investigation reported in the Indian press, they changed who was allowed to approve what. |
| b5 | OK 1.00 |  | One identity, they allege, ended up holding both keys. |
| b6 | BAD 0.90 | user name → username | Investigators found a username nobody could explain. Five letters. T-M-P-O-S. |
| b7 | OK 1.00 |  | and the one-time passwords. Police say that Step was tampered with too. The payments went through without the real account holders ever confirming them. |
| b8 | OK 1.00 |  | So for four days the bank was sending out money and every check it ran said yes. |
| b9 | BAD 0.67 | thousand one hundred and thirteen → 113 | Transfer after transfer, 1,113 of them. |
| b9b | OK 1.00 |  | Not one big transfer, hundreds and hundreds of smaller ones, spread over four days. |
| b10 | BAD 0.89 | eight hundred and sixty → 860 | Most of it came out of one account, a Maharashtra government fund that pays for roads in villages, about 860 million rupees. |
| b11 | BAD 0.81 | thirty nine → 39; b c c i → bcci | Another 39 million came out of an account linked to the BCCI, the body that runs cricket in India. |
| b12 | OK 1.00 |  | How the attackers first got in is still not known. |
| b13 | OK 1.00 |  | And for four days, nobody at the bank noticed. |
| d1 | BAD 0.90 | fifty seven → 57 | The transfers didn't go to one account. They went to accounts at 57 banks. |
| d2 | OK 1.00 |  | Many of them, police say, are what investigators call money mule accounts. |
| d3 | OK 1.00 |  | A mule account is a bank account rented out. The owner gets a commission, someone else uses it to move money. |
| d4 | BAD 0.67 | seventy one thousand → 71 000; thirty five thousand → 35 000 | Investigators have now flagged more than 71,000 accounts. Over 35,000 are frozen. |
| d4b | OK 1.00 |  | The first six people police detained had, police say, received more than a hundred million rupees between them. |
| d5 | OK 1.00 |  | But a lot of the money didn't stay digital for long. |
| d6 | BAD 0.87 | five hundred and ten → 510 | Pune's police commissioner says about 510 million rupees was taken out in cash. More than half of everything. |
| d6b | OK 1.00 |  | And once cash leaves a branch, following it gets much harder. |
| d7 | BAD 0.88 | thirteen → 13 | Across 13 states, Maharashtra, Kerala, Karnataka, Delhi, Gujarat. |
| d8 | BAD 0.85 | four hundred and fifty → 450; cheques → checks | Cash machines have daily limits, so most of it, around 450 million, came out over the counter with checks and withdrawal slips. |
| d9 | OK 1.00 |  | Ordinary branches, ordinary forms, real names on real accounts. |
| d10 | OK 1.00 |  | Some of the rest, investigators say, was turned into crypto — they're tracing wallets and exchange accounts. |
| d11 | BAD 0.71 | two hundred and ten → 210 | Frozen so far, about 210 million rupees. |
| d12 | OK 1.00 |  | So roughly a quarter is stopped, more than half is cash, and somewhere someone is holding it. |
| e1 | OK 1.00 |  | Here's the part that made headlines in India. |
| e1b | CHECK 0.92 | the fourth of → four | On 4 December, 10 days before the first transfer, the Governor of India's central bank had warned in public about cyber threats to banks. |
| e2 | BAD 0.87 | the nineteenth of → 19; adviser → advisor | On 19 November, almost a month before the attack, India's Deputy National Security Advisor chaired a meeting on cyber threats to banks. |
| e3 | OK 1.00 |  | The central bank was there. The national cyber agency was there. Banks were there. |
| e4 | CHECK 0.95 | defences → defenses | A list of suspicious internet addresses was handed out with an instruction, tighten your defenses and watch for these. |
| e5 | OK 1.00 |  | According to the Indian Express, some of the addresses used against Bank of Maharashtra were on that list. Addresses traced to China and Hong Kong. |
| e6 | OK 1.00 |  | An address is where a connection comes from. It isn't who's behind it. Nobody has been publicly identified as the attacker. |
| e7 | OK 1.00 |  | Weeks earlier, India's cyber agency had also warned about a group it calls Crafty Falcon, using public AI tools to automate attacks on payment systems. |
| e8 | OK 1.00 |  | No official source has linked that group to this case. |
| e9 | OK 1.00 |  | What the sources don't say is what the bank did with the list. |
| e10 | OK 1.00 |  | And Pune has seen this before. |
| e11 | BAD 0.87 | nine hundred and forty → 940 | In August 2018, another bank in the same city, Cosmos, lost about 940 million rupees in two days. |
| e12 | CHECK 0.96 | twenty → 20 | That time, the attackers went through the system that talks to cash machines. Cloned cards were used to pull out money in more than 20 countries. |
| e13 | OK 1.00 |  | Eight years later, almost the same amount, a different door. |
| f1 | BAD 0.81 | nine hundred and twenty five → 925 | So, as of the end of December, 925 million rupees out in four days. |
| f2 | OK 1.00 |  | Every customer refunded by the bank, more than half of the money gone in cash, about a quarter frozen. |
| f3 | OK 1.00 |  | Four arrests on the cash side, the door itself still a mystery. |
| f3b | OK 1.00 |  | And the people who actually broke in, no names, no faces, no arrests. |
| f4 | OK 1.00 |  | And if anyone offers you money to use your bank account, now you know what it's for. |
| f5 | BAD 0.81 | four hundred and fifty thousand → 450 000 | It all started with one text message, about 450,000 rupees, that one company refused to ignore. |
| f6 | OK 1.00 |  | This is Siphon Files. Every claim in this video is sourced in the description. |
| h1 | BAD 0.86 | two hundred → 200 | The police in Pune put 200 people on the case. |
| h2 | BAD 0.84 | the twenty seventh of → 27 | On 27 December, they made the first arrests. A couple, picked up in Pune. |
| h2b | BAD 0.89 | sixteen → 16 | By then, police had questioned more than 16 people. |
| h3 | CHECK 0.92 | thirteen → 13 | Police allege they used about 13 million rupees of the stolen money. |
| h4 | CHECK 0.95 | allege → alleged | and they alleged the couple found bank accounts through middlemen by offering the owners a commission dressed up as an investment. |
| h5 | CHECK 0.94 | barmer → barmah | The next day, two more. Two men from Barmah, in Rajasthan, accused of making cash withdrawals. |
| h6 | OK 1.00 |  | Four people arrested, all of them so far on the money's way out. |
| h7 | OK 1.00 |  | None of them is accused of breaking into the bank. |
| h8 | CHECK 0.93 | bank's → bank | The people who got inside the bank systems who rewrote the keys haven't been named. |
| h9 | OK 1.00 |  | Police are still following the money, crypto included. The investigation is open. |
| k1 | OK 1.00 |  | It wasn't the bank's monitoring that noticed, it was a customer. |
| k2 | BAD 0.89 | recognise → recognize; seventeenth → 17th | A company in Pune, with text alerts switched on, saw a debit it didn't recognize, on the 17th. |
| k3 | OK 1.00 |  | It emailed the bank, we never made this payment. |
| k4 | BAD 0.86 | maha pay → mahapay | the bank's software team opened MahaPay and found the trail. |
| k5 | BAD 0.88 | eighteenth → 18th; nineteenth → 19th | On the 18th, the bank went to the police. On the 19th, it told the stock exchanges. |
| k6 | OK 1.00 |  | That first filing didn't say how much was gone, it said the impact was not expected to be material. |
| k7 | CHECK 0.91 | per cent → ∅ | The next trading day, the bank's shares fell about 6%. |
| k8 | CHECK 0.96 | twentieth → 20th | On the 20th, the cricket board put out its own statement. The bank had put every rupee back. The board had lost nothing. |
| k8b | OK 1.00 |  | The board added that the attack had hit the bank's systems, not its own controls, which need two people to sign. |
| k9 | BAD 0.88 | eight hundred and sixty → 860 | The money for the village roads came back as well. About 860 million rupees put back by the bank. |
| k10 | CHECK 0.94 | bank's → banks | So the customers were made whole, which means the money that's missing now is the banks. |
| k11 | OK 1.00 |  | and that money was already moving. |
| t1 | BAD 0.89 | the seventeenth of → 17 | On 17 December, a company in the Indian city of Pune got a text message from its bank. |
| t2 | BAD 0.79 | four hundred and fifty thousand → 450 000 | 450,000 rupees had just left its account. Nobody at the company had sent it. |
| t3 | OK 1.00 |  | They wrote to the bank, the bank's engineers went looking, and the small transfer turned out to be the end of a very long thread. |
| t4 | BAD 0.90 | thousand one hundred → 100 | Over four days, more than 1,100 transfers had left Bank of Maharashtra, one of India's state-owned banks. |
| t5 | BAD 0.65 | nine hundred and twenty five → 925; rupees → ∅; dollars → ∅; fifty seven → 57 | ₹925 million, about $10 million, sent to accounts at 57 different banks. |
| t6 | OK 1.00 |  | Among the accounts that were drained, a state fund for rural roads and India's cricket board. |
| t6b | OK 1.00 |  | Nobody clicked a bad link. Nobody gave away a password. So how did the money get out and where did it go? |

37 lines to look at

## Words heard with low confidence (p < 0.6)

| line | words |
|---|---|
| a2 | MahaPay.@2.4s p0.60 |
| a7 | And@0.0s p0.55 |
| b6 | T@4.4s p0.54, -M@4.5s p0.59 |
| b7 | and@0.0s p0.60, Step@2.6s p0.31, too.@3.5s p0.58 |
| b8 | and@2.4s p0.50, check@3.2s p0.54 |
| b9 | Transfer@0.0s p0.59 |
| b13 | And@0.0s p0.53 |
| d2 | money@3.1s p0.58 |
| d4b | a@4.1s p0.50 |
| d6 | 510@1.8s p0.55 |
| d6b | And@0.0s p0.50 |
| d10 | —@3.3s p0.09 |
| d11 | Frozen@0.0s p0.59 |
| e2 | November,@0.7s p0.60, Deputy@3.5s p0.39 |
| e4 | tighten@4.7s p0.46 |
| f3b | And@0.0s p0.46 |
| k4 | the@0.0s p0.55 |
| t6b | and@5.5s p0.46 |
