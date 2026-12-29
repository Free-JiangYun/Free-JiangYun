# Free-JiangYun

I build FuHuo, a set of tools for filtering email, following speech and reading in two languages.

## One journey, three tools

**[Try the bilingual demos](https://free-jiangyun.github.io/fuhuo-mail/)** · [中文体验](https://free-jiangyun.github.io/fuhuo-mail/?lang=zh) · [Website](https://fuhuo.de/)

I turned a boarding announcement from Grok chat into a test for [FuHuo Mail](https://github.com/Free-JiangYun/fuhuo-mail), then added three similar emails. [Change the filter](https://free-jiangyun.github.io/fuhuo-mail/#mail) to see why each message gets through or stays out. The browser and Python matchers agreed on all 1,536 checks.

| [FuHuo Live Captions](https://github.com/Free-JiangYun/fuhuo-live-captions) | [FuHuo Translate](https://github.com/Free-JiangYun/fuhuo-translate) |
| --- | --- |
| [![A station announcement with all three sentences restored](https://raw.githubusercontent.com/Free-JiangYun/fuhuo-live-captions/main/preview.png)](https://github.com/Free-JiangYun/fuhuo-live-captions) | [![A bilingual page about high-speed rail](https://raw.githubusercontent.com/Free-JiangYun/fuhuo-translate/main/preview.png)](https://github.com/Free-JiangYun/fuhuo-translate) |
| **Windows · Python** | **Chromium · JavaScript** |
| What if the translator skips “Please mind the gap”? See how the client catches the missing sentence and retries. | How many paragraphs fit in one request? Explore the difference seven characters make, then restore the original page. |

## How I test

I use Grok to propose examples, then compare its predictions with the software’s output. In the page test, Grok grouped 77 characters under a 70-character limit. That mistake became a useful boundary test.

The caption and translation repositories each include a 20-second video, an offline replay and a small checker you can run against recorded results. The examples use synthetic text so you can try them without an account, a microphone or an API key.
