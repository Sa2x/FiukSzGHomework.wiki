CAFFParser osztaly

metodusai:
- parseCaff
  elso 20 byte, ebbol ki kell nyernunk a num-anim-ot, utolso 8 byte
  (numanim+1)-szer parseBlock-ot()
- parseBlock
  id alapjan eldonti, hogy parseCredits vagy parseAnimation