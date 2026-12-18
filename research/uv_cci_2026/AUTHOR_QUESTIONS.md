# Author questions

These are factual gaps that the records available during editing could not resolve. The report states each gap as unknown rather than filling it, and an answer would let the text say more. Section numbers refer to the revised `main.pdf`.

## Specimens and capture

1. **Number of boards.** How many physical boards were photographed in each folder? Was any board photographed in more than one folder (for example, white-light proper and UV proper)? If board identities can be reconstructed, the folds could be grouped by board (Sections 4.1, 6.3, Eq. 23).
2. **Partial → proper transition.** The last partial and the first proper UV photograph are 19 s apart (11:04:48 and 11:05:07). Were the proper boards different boards from the partial ones, and was anything (board, fixture, lamp, phone position) changed between the two series? The report draws no conclusion from the interval (Section 4.1).
3. **Panel dimensions.** What are the long and short sides of the imaged panel? The report assumes a long side of L = 70 mm, but the imaged outline has an aspect ratio of about 1.75:1, and the folder README says "70×70 mm". All µm/px values depend on L (Eq. 5).
4. **UV source and optics.**
   - Which UV lamp was used (model, peak wavelength, power or distance)?
   - Was any filter on the phone camera?
   - What does "IR" mean in the folder names (`UV_IR_*`)?
5. **Zoom setting.** UV photographs used the phone's 2× setting and white-light photographs the 1× setting. Was this deliberate? The answer matters for the white-light result in Section 6.1.
6. **Excluded images.** Why were 11 white-light proper images not marked *Completed* (184 imported, 173 used)?

## Coating condition and reference masks

7. **Partial boards.** How were the partial boards produced, and which zones were left uncoated?
8. **Proper boards.** Did anyone check the proper boards against the coating drawing or by another inspection method? If so, who checked them and how?
9. **Mask review.** Were the 701 final masks visually checked beyond what the annotation edit log records? The log shows no pixel corrections and a median of 0.5 s per image (Section 4.3).
10. **Coating drawing.** Is the coating drawing (must-coat and keep-out regions) available, so that C_R and C_K (Eq. 3) can be tested?

## Production context

11. **Decision costs.**
    - What is the approximate NOK prevalence π in production?
    - What is the ratio of the cost of an accepted NOK board to that of a rejected good board (c_FN/c_FP)?
    - What does a manual review cost (c_R)?

    These would allow the operating point to be chosen with Eq. 22 instead of macro-F1.
12. **Factory PC.** What are the takt time and the CPU of the target PC? The report measured inference only, on an AMD EPYC 7452 with 4 and 8 threads (Section 5.5).
13. **Second session.** Is a second capture session possible, with fresh boards of all three conditions in interleaved order? This is the main validation action in Table 12.
