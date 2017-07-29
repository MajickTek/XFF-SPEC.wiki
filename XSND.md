Now we're on to sounds. The eXtensible Sound Format is much more complicated than the XIMG format.

We have one new structure, SOUND, which requires if-else logic to be functional.

Let's have a look:

    SOUND
    {
      ID STRING
      dataFormat U8
      dataLength U32
      
      // 8-bit samples
      if(dataFormat == 0x00)
      {
        data U8[dataLength]
      }
      
      // 16-bit samples
      if(dataFormat == 0x01
      {
        data U16[dataLength]
      }
      
      // 32-bit samples
      if(dataFormat = 0x02)
      {
        data U32[dataLength]
      }
    }

That is the long sound format. The if statements tell the format what to do for different sound encodings.