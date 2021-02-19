# An example swap for waterlord.

```lua
function oath.swaps.waterlord(event, arg)
  if oath.pause or not oath.active("waterlord") then return end
  if event == "oath got class" and arg == "waterlord" then
    -- This block of code fires once, upon detecting the class.
    oath.set({
      latched = 1,
      paralysis = 2,
      slickness = 2,
      anorexia = 2,
      haemophilia = 3, 
      lethargy = 3,
      nausea = 3,
      weariness = 3,
      clumsiness = 4,
      asthma = 4,
    })
    -- This is the variable used to store the waterlord curing mode. 
    -- We'll set it to one, because we're putting ginseng above kelp atm. 
    oath.swaps.wlmode = 1
  elseif event == "oath got aff" or event == "oath lost aff" then
    -- This block of code fires every time you receive or cure an affliction.
    -- The following if statement compares the number of ginseng affs with the number of kelp affs.
    -- It also checks the value of wlmode, so as to not send the same priorities on repeat if, say, you constantly have more ginseng affs than kelp,
    if oath.count({"haemophilia", "lethargy", "nausea"}) < oath.count({"weariness", "asthma", "clumsiness"}) and oath.swaps.wlmode == 1 then
      oath.set({
        haemophilia = 4,
        lethargy = 4,
        nausea = 4,
        weariness = 3,
        clumsiness = 3,
        asthma = 3,
      })    
      -- We've put kelp above ginseng, so we set wlmode to 2.
      oath.swaps.wlmode = 2
    elseif oath.swaps.wlmode == 2 then
      oath.set({
        haemophilia = 3,
        lethargy = 3,
        nausea = 3,
        weariness = 4,
        clumsiness = 4,
        asthma = 4,
      })
      -- We've put ginseng above kelp again, so we set wlmode to 1.
      oath.swaps.wlmode = 1
    end
  elseif event == "oath lost class" and arg == "waterlord" then
    oath.set({
      latched = 1,
      paralysis = 1,
      slickness = 4,
      anorexia = 1,
      haemophilia = 5, 
      lethargy = 4,
      nausea = 4,
      weariness = 3,
      clumsiness = 3,
      asthma = 2,
    })
  end
end

registerAnonymousEventHandler("oath got class", "oath.swaps.waterlord")
registerAnonymousEventHandler("oath got aff", "oath.swaps.waterlord")
registerAnonymousEventHandler("oath lost aff", "oath.swaps.waterlord")
registerAnonymousEventHandler("oath lost class", "oath.swaps.waterlord")
```