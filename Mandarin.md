## Lexical Entry
### Lemma
A lexical entry owns one lemma, which represent its standard form. In chinese, there is very few flexion: graphical (他-她), other...?

Three fields: `simplified`, `traditional` and `pinyin`

### Part of Speech
A complete list of Mandarin parts of speech can be found [here](http://resources.allsetlearning.com/chinese/grammar/Parts_of_speech_list).

A reduced list can be (where the most important are bolded):

1. **Noun**
  1. **Common Noun**
  1. Proper Noun
  1. **Noun of Locality**
  1. Location Noun
  1. **Temporal Noun**
1. **Pronoun**
1. **Verb**
1. **Adjective**
1. **Adverb**
1. **Measure word**
1. **Conjunction**
1. **Preposition**
1. Particle
1. Interjection
1. Number word
1. Onomatopoeia

### Type
This traits is used to differentiate lexical entries of different structure. A list could be:

1. Bound root
1. Word
1. Idiom
1. Saying
1. Institutionalized utterance
1. Sentence frame
1. Text frame

### Syntactico-lexical Categories
This traits is used to characterize the relationship that exist between the constituents of a complexe lexeme. This concerns only lexemes from 2 to 4 characters long.

For monosyllabic lexeme:

1. Bound root
1. Free root

For complexe lexemes (2-4 characters):

1. Juxtapositional type
  1. synonymous (all pos, depend 2 or 4 chars)
    1. regular
      - reversed form (AB <=> BA) for some
    1. abbreviated (≠ ordinary disyllabic abbreviation)
      - disyllabic combinatory form (A*B* <=> AA'BB')
    1. agglutinated
  1. hyponymous (2|3|4)
  1. antonymous (2|3|4|2n)
  1. sequential (2|4)
  1. quantifying (2)
  1. phoneasthetic (2)
1. Modificational type
1. Governmental type (?should be separable)
1. Predicational type
1. Complemental type (?may take a 得/不 infix)

## Composition
### Workflow
1. The user create a new AtomicLexicalEntry using the regular way, by specifying its representations.
2. The user split the main representation string into smaller ones defining components. This will change the type of the lexical entry to CompositeLexicalEntry, and build the right `CompositionRelation` filling its `text` field with the component text representation.
3. For each of the `CompositionRelation`, the user can manually select the `LexicalEntry` object corresponding to its `text`.

### New actions
For a lexical entry `开玩笑`:

1. `POST /cmn/lexical_entries/123/components` with param `components: "开 玩笑"` should changed it to composite lexical entry.
2. `PUT /cmn/lexical_entries/123/components/1` with param `component_id: 456` should specify a real `LexicalEntry` for the composition relation.

### New view
The view of lexical entry should be modify to contain:

- components (in the case of a composite lexical entry)
- button & form to post the components string definition

### Notes
1. Posting a component string without spaces (thus defining an atomic entry) should change the lexical entry back to an `AtomicLexicalEntry`.