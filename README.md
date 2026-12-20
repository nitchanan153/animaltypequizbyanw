# Which animal are you? · คุณคือสัตว์ตัวไหน?

A bilingual (English + Thai) animal personality quiz for ages 14 to 25: secondary school, university and first jobs.

People answer 30 questions, each with 4 choices, and get one of 8 animals: dolphin, otter, elephant, capybara, eagle, cat, owl or panda.

## How the types work

The quiz scores three traits, 10 questions each. The 4 choices score +2, +1, -1 or -2 toward one side of the trait, and the choices appear in a mixed order. If a trait ends exactly even, the latest answer on that trait decides.

| Trait | Sides | Questions |
| --- | --- | --- |
| Social energy | Pack (ฝูง) or Solo (เดี่ยว) | 10 |
| Pace | Spark (ไว) or Steady (ชัวร์) | 10 |
| Role | Lead (นำทีม) or Support (หนุนทีม) | 10 |

| Animal | Pack or Solo | Spark or Steady | Lead or Support |
| --- | --- | --- | --- |
| Dolphin · โลมา | Pack | Spark | Lead |
| Otter · นาก | Pack | Spark | Support |
| Elephant · ช้าง | Pack | Steady | Lead |
| Capybara · คาปิบาร่า | Pack | Steady | Support |
| Eagle · อินทรี | Solo | Spark | Lead |
| Cat · แมว | Solo | Spark | Support |
| Owl · นกฮูก | Solo | Steady | Lead |
| Panda · แพนด้า | Solo | Steady | Support |

Each result shows the three trait bars, strengths, a growth tip, a fun animal fact and a Deep Talk discussion question.

Students can share their result (on phones this opens the share sheet with a picture of the result card, elsewhere it copies a message and link) or save the result card as a PNG. A link ending in an animal name, such as `#owl`, opens that animal's profile.

## Running it

The footer shows how many people have opened the quiz, counted once per browser with the free [Abacus](https://abacus.jasoncameron.dev) counting API. If the counter can't be reached, the page hides the count and shows only "created by NWL".

Everything is in one file, `index.html`. Open it in a browser, or turn on GitHub Pages for this repository to get a link students can open on their phones.

This quiz is for fun and reflection. It is not a scientific personality test.
