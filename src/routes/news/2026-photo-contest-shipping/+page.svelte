<script>
  import MetaTags from "../../../components/MetaTags.svelte";
  import PrimaryBtn from "../../../components/buttons/PrimaryBtn.svelte";
  import H2 from "../../../components/headers/H2.svelte";
</script>

<MetaTags
  title="【お知らせ】2026鳥羽丸フォトコンテスト 賞状・副賞等の発送完了"
  description="2026鳥羽丸フォトコンテストの受賞者のうち、郵送をご希望の方へ賞状・副賞等を12月4日に発送しました。"
  href="/news/2026-photo-contest-shipping"
/>

<main>
  <article>
    <H2 newsDatetime="2026-12-05 19:00">
      【お知らせ】2026鳥羽丸フォトコンテスト 賞状・副賞等の発送完了
    </H2>

    <div>
      <p>
        2026鳥羽丸フォトコンテストには多数のご応募をいただき、誠にありがとうございました。
        <br />
        受賞者のうち、事前に郵送をご希望いただいた方々へ、賞状・副賞等を12月4日に発送いたしました。
        <br />
        <br />
        数日以内にお手元に届く予定です。万が一、2週間を過ぎても届かない場合は、お手数ですが
        <a href="mailto:tobamaru.project@gmail.com">tobamaru.project@gmail.com</a>
        までご連絡ください。
        <br />
        <br />
        今後ともTobamaru Project Team並びに鳥羽丸フォトコンテストをよろしくお願いいたします。
      </p>
      <div class="link-area">
        <PrimaryBtn
          label="報道発表資料（PDF）"
          href="/news/2026-photo-contest-shipping/notice.pdf"
        />
      </div>
    </div>
  </article>

  <div class="cover-area">
    <a
      href="/news/2026-photo-contest-shipping/notice.pdf"
      target="_blank"
      rel="noopener noreferrer"
    >
      <img
        src="/news/2026-photo-contest-shipping/page-1.webp"
        alt="賞状・副賞等の発送完了のお知らせ"
        style="max-width: 500px; width: 100%;"
      />
    </a>
  </div>
</main>

<style>
  .link-area {
    margin-top: 1rem;
  }
  .cover-area {
    margin-top: 5rem;
  }
</style>
