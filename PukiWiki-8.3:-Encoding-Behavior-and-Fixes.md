## Character Encoding Detection for `.dat` Files

To confirm the source encoding of `.dat` files, we used the `show4dat` plugin to inspect the raw content. The plugin successfully identified the encoding as **CP932**, which aligns with the observed behavior during rendering.

This confirms that PukiWiki assumes `.dat` files are encoded in CP932 and converts them to UTF-8 for display. This behavior is consistent across multiple test cases.

Accurate encoding detection is essential to avoid garbled text, especially when dealing with legacy content or migrating from older environments.

# Character Encoding Behavior in PukiWiki and Verification

## Summary

Based on recent testing, it appears that PukiWiki performs character encoding conversion from **CP932 to UTF-8**. This was confirmed by observing that pages originally encoded in CP932 are displayed correctly after conversion.

## Details

Using the `show4dat` plugin, we analyzed the character encoding of `.dat` files and confirmed that the source encoding is CP932. The plugin correctly interpreted the characters, and the output was rendered properly in UTF-8.

## Verification Page

You can verify the behavior on the following test page:

[https://neogamma.loader.jp/?一番くじ+勝利の女神：NIKKE+CHAPTER6.html](https://neogamma.loader.jp/?%E4%B8%80%E7%95%AA%E3%81%8F%E3%81%98+%E5%8B%9D%E5%88%A9%E3%81%AE%E5%A5%B3%E7%A5%9E%EF%BC%9ANIKKE+CHAPTER6.html)

This page demonstrates proper rendering of Japanese characters originally stored in CP932 encoding.

## Notes

- This behavior is important when handling legacy `.dat` files or migrating content from older PukiWiki installations.
- Ensuring consistent encoding handling prevents garbled characters and improves compatibility with modern PHP versions.
