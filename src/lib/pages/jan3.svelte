<script lang="ts">
let width = $state(1280);
</script>

<svelte:window bind:innerWidth={width} />

{#snippet Frame1171275481Mobile()}
    <div class="content-stretch flex gap-[10px] h-[54px] items-center justify-center relative shrink-0" data-node-id="64:48003">
      <div class="[word-break:break-word] flex flex-col font-['Casual_Human:Regular',cursive] justify-end leading-[0] not-italic relative shrink-0 text-[#f85452] text-[55.008px] text-left tracking-[-0.02em] w-[198.816px]" data-node-id="64:48005">
        <p class="leading-[1.4]">AJ</p>
      </div>
    </div>
{/snippet}

{#snippet CompanyMobile()}
    <div class="content-stretch flex h-[56px] items-center relative shrink-0 w-[94px]" data-name="Company" data-node-id="64:48002">
      {@render Frame1171275481Mobile()}
    </div>
{/snippet}

{#snippet Frame1171275480Mobile()}
    <a class="content-stretch cursor-pointer flex items-start relative shrink-0 w-[85px]" href="/" target="_self" data-node-id="64:48000">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] mr-[-38px] not-italic relative shrink-0 text-[#f85452] text-[16px] text-left tracking-[-0.02em] whitespace-nowrap" data-node-id="64:48001">
        <h2 class="block leading-[1.2] mb-0 whitespace-pre">Created </h2>
        <h2 class="block leading-[1.2] whitespace-pre">by:</h2>
      </div>
      {@render CompanyMobile()}
    </a>
{/snippet}

{#snippet PrimaryButtonMobile()}
    <a class="bg-[#f85452] content-stretch cursor-pointer flex gap-[8px] h-[56px] items-center justify-center overflow-clip px-[12px] py-[8px] relative shrink-0" data-name="Primary button" data-node-id="64:48007" href="/#itinerary" data-site-hover="button">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[16px] text-center text-white tracking-[-0.005em] whitespace-nowrap" data-node-id="64:48009">
        <p class="leading-[1.45]">Itinerary</p>
      </div>
    </a>
{/snippet}

{#snippet ButtonsMobile()}
    <nav class="content-stretch flex items-center relative shrink-0" data-name="Buttons" data-node-id="64:48006">
      {@render PrimaryButtonMobile()}
    </nav>
{/snippet}

{#snippet MenuMobile()}
    <div class="backdrop-blur-[35px] content-stretch flex gap-[120px] items-center pl-[16px] pr-[8px] py-[8px] relative shrink-0" data-name="Menu" data-node-id="64:47999">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      {@render Frame1171275480Mobile()}
      {@render ButtonsMobile()}
    </div>
{/snippet}

{#snippet Header1Mobile()}
    <header class="content-stretch fixed flex items-center justify-center left-0 p-[24px] top-0 w-[375px] z-[9999]" data-name="Header 1" data-node-id="64:47998">
      {@render MenuMobile()}
    </header>
{/snippet}

{#snippet Frame1171275482Mobile()}
    <div class="absolute content-stretch flex items-center justify-center left-[0.5px] py-[8px] top-[360px] w-[360px]" data-node-id="64:47794">
      <div aria-hidden="true" class="absolute border-[#f85452] border-solid border-t inset-0 pointer-events-none"></div>
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[#f85452] text-[20px] text-center tracking-[-0.04em] uppercase w-[413.332px]" data-node-id="64:47795">
        <p class="leading-[1.2]">Home Jan.3</p>
      </div>
    </div>
{/snippet}

{#snippet EditTextVibrantOrangeMobile()}
    <div class="-translate-x-1/2 -translate-y-1/2 absolute h-[170.579px] left-[calc(50%+0.5px)] top-1/2 w-[129px]" data-name="Edit text/Vibrant orange" data-node-id="64:48289">
      <div aria-hidden="true" class="absolute border-[#f85452] border-[1.066px] border-solid inset-0 pointer-events-none"></div>
    </div>
{/snippet}

{#snippet CopyOfPhotoToVectorCopyOfPhotoToVector202611262137151Mobile()}
    <div class="absolute h-[104.953px] left-[8.31px] top-[15.09px] w-[105.978px]" data-name="Copy of Photo to vector_Copy of Photo to vector_2026-11-26_21-37-15 1" data-node-id="64:48291">
      <svg class="absolute block inset-0 size-full" fill="none" height="104.953" preserveAspectRatio="none" viewBox="0 0 105.978 104.953" width="105.978">
        <g clip-path="url(#clip0_0_30731)" id="Copy of Photo to vector_Copy of Photo to vector_2026-11-26_21-37-15 1">
          <path d="M-0.000746101 0H105.977V104.953H-0.000746101V0Z" fill="#F85452" id="Vector" />
          <path d="M52.3628 49.1114C53.4909 48.467 55.4097 47.616 56.6278 47.0314L65.3301 42.8726L74.1302 38.6499C78.7306 36.4228 83.4069 34.1837 88.3043 32.6762C90.2422 32.0797 94.4234 31.1391 96.2118 32.0843C96.5347 32.156 97.5479 32.454 97.7978 32.6331C98.9761 32.6484 102.267 32.5615 102.269 34.299C102.27 35.3021 101.03 36.835 100.346 37.4892C100.282 37.5508 100.214 37.6095 100.145 37.6652C99.8082 38.1132 98.9813 38.8444 98.5419 39.215C94.9274 42.2654 90.6251 44.3068 86.3876 46.3334L77.8126 50.3925L74.6591 51.8583C73.0705 52.5974 72.7015 52.5151 71.9336 54.1939C72.7646 53.8234 76.1008 52.4116 76.982 52.38C77.5947 52.2801 78.0201 52.2817 78.5453 52.6802C79.3339 53.2774 79.8426 54.4196 79.9715 55.3775C80.1044 56.3623 79.9756 57.4983 78.9634 57.949L78.9707 58.0225C77.5192 58.8371 75.8643 59.5114 74.315 60.1226C73.1765 60.5724 72.0609 60.9377 70.8231 60.7607C71.0916 62.924 71.0026 62.584 68.9974 63.5098C68.6414 63.6744 68.2492 63.8374 67.9014 64.018C67.0166 63.4658 66.0101 62.8055 65.1138 62.3045C64.5788 62.5068 62.7272 63.4099 62.364 63.3887L62.2998 63.3219C62.3159 62.8303 63.2789 61.9132 63.5267 61.4718C63.5076 61.4376 63.489 61.4035 63.4698 61.3693C63.2633 61.2684 63.2509 61.242 63.0041 61.3228C62.4059 61.5173 61.1992 62.3123 60.5787 62.0509C60.5854 61.7083 61.5133 60.8249 61.6281 60.4331C60.9901 60.3974 59.7606 61.4609 58.2309 61.4956C58.5513 60.989 58.9047 60.6034 59.2819 60.1423C57.5857 60.7706 56.1673 61.4009 54.3923 61.8925C53.5101 62.1373 52.3266 62.3795 51.5206 62.6507C51.0078 62.823 49.7377 63.5124 49.1878 63.7872C48.0319 64.3611 46.8647 64.9123 45.6871 65.4396C41.3744 67.3022 36.8312 68.5763 32.1794 69.2294C31.553 69.3231 29.7927 69.5751 29.1804 69.5669C28.2879 69.7516 27.0508 69.6947 26.2503 69.8427C26.3667 70.0306 26.3229 70.4068 26.3127 70.6485C25.7832 70.9041 25.1623 71.1106 24.5944 71.2633C24.1401 71.0966 22.6769 70.4275 22.2434 70.1843C20.007 70.1827 16.3035 71.3953 15.9742 68.2741C14.7574 67.8766 13.0268 67.4678 11.7593 67.1247C9.14541 66.4022 6.52747 65.6953 3.90561 65.0028C4.25931 64.8284 5.36503 64.2949 5.69605 64.2685C6.61896 64.195 7.90581 64.3171 8.85226 64.359C11.4356 64.4641 14.0181 64.5904 16.5994 64.7384C15.845 62.7884 14.711 60.4839 13.8567 58.5369L11.357 52.9053C10.7628 51.5603 10.1503 50.1027 9.51297 48.7871C10.5257 48.3135 12.1415 47.409 13.142 47.1237C13.6167 47.3396 15.3744 48.714 15.9065 49.1091C18.1457 50.7504 20.3762 52.4033 22.5981 54.0682C23.8963 55.0292 25.2334 56.0523 26.5988 56.9093C27.5605 57.4833 28.5149 57.6608 29.6031 57.6489C31.5954 57.6261 33.9068 57.0035 35.8476 57.0149C36.0625 56.9554 37.0671 56.4456 37.328 56.3173L40.9807 54.5137C41.4214 54.2959 42.3981 53.7799 42.8154 53.6464C42.363 53.4249 39.8515 52.7055 39.209 52.499C38.6759 52.7324 36.3141 53.8648 35.855 53.5527C35.8745 53.2603 36.6912 52.1652 36.9162 51.8407C35.777 51.4156 34.1658 50.9824 32.9754 50.6207L25.3954 48.3417C24.209 47.9916 22.9684 47.7184 21.8107 47.2859C21.4244 47.1416 21.0121 46.9436 20.6888 46.6848C20.2777 46.3558 17.0476 41.5509 16.6747 40.8856C17.0746 40.7736 17.3175 40.7325 17.7261 40.6968C18.198 40.9497 18.9191 41.548 19.355 41.8962L21.7122 43.7906C22.2049 44.1869 22.9822 44.8215 23.5702 45.0433C24.7472 45.4874 26.3526 45.6197 27.6222 45.778C28.8514 45.9302 30.0798 46.0889 31.3073 46.254L44.3233 48.0219L49.6529 48.7583C50.3345 48.8533 51.7745 49.0953 52.3628 49.1114Z" fill="#2A1F20" id="Vector_2" />
          <path d="M13.142 47.1229C13.6167 47.3388 15.3744 48.7133 15.9065 49.1083C18.1457 50.7497 20.3762 52.4025 22.5981 54.0674C23.8963 55.0284 25.2334 56.0516 26.5988 56.9086C27.5605 57.4825 28.5149 57.66 29.6031 57.6481C31.5954 57.6253 33.9068 57.0028 35.8476 57.0141C36.0625 56.9546 37.0671 56.4449 37.328 56.3165L40.9807 54.513C41.4214 54.2951 42.3981 53.7791 42.8154 53.6456C42.5778 54.13 41.986 54.7717 41.9246 55.2587C42.2764 55.6862 44.8849 54.3789 45.3713 54.1709C46.2355 54.5207 46.8081 54.7774 47.625 55.238C47.2367 55.7768 46.7686 56.4174 46.4519 57.0022C47.4733 56.9282 48.128 56.6415 49.0804 56.2876L51.5203 57.9949C50.8977 58.3525 49.9769 58.7509 49.304 59.0646L45.4032 60.8769C39.9145 63.4247 34.1154 66.063 29.1804 69.5661C28.2879 69.7508 27.0508 69.6939 26.2503 69.8419C26.3667 70.0298 26.3229 70.406 26.3127 70.6477C25.7832 70.9034 25.1623 71.1098 24.5944 71.2625C24.1401 71.0959 22.6769 70.4267 22.2434 70.1835C20.007 70.1819 16.3035 71.3945 15.9742 68.2733C14.7574 67.8759 13.0268 67.467 11.7593 67.1239C9.14541 66.4015 6.52747 65.6945 3.90561 65.0021C4.25931 64.8277 5.36503 64.2941 5.69605 64.2677C6.61896 64.1942 7.90581 64.3164 8.85226 64.3583C11.4356 64.4633 14.0181 64.5896 16.5994 64.7376C15.845 62.7876 14.711 60.4831 13.8567 58.5362L11.357 52.9045C10.7628 51.5595 10.1503 50.1019 9.51297 48.7864C10.5257 48.3128 12.1415 47.4082 13.142 47.1229Z" fill="#FAF6F5" id="Vector_3" />
          <path d="M13.142 47.1229C13.6167 47.3388 15.3744 48.7133 15.9065 49.1083C18.1457 50.7497 20.3762 52.4025 22.5981 54.0674C23.8963 55.0284 25.2334 56.0516 26.5988 56.9086C27.5605 57.4825 28.5149 57.66 29.6031 57.6481C31.5954 57.6253 33.9068 57.0028 35.8476 57.0141C35.101 57.4307 34.2104 57.836 33.4304 58.2174L29.19 60.2916L24.0607 62.7964C23.1031 63.2632 22.0345 63.8092 21.0682 64.2351L20.4688 64.5187C20.2136 64.6543 19.9454 64.7914 19.6947 64.9322C20.6072 64.9953 21.5209 65.0404 22.4353 65.0673C22.1128 65.7256 21.6462 66.3192 20.989 66.6535C19.6967 67.3102 18.1213 67.9597 16.7496 68.4255L16.6811 68.4477L15.9742 68.2733C14.7574 67.8759 13.0268 67.467 11.7593 67.1239C9.14541 66.4015 6.52747 65.6945 3.90561 65.0021C4.25931 64.8277 5.36503 64.2941 5.69605 64.2677C6.61896 64.1942 7.90581 64.3164 8.85226 64.3583C11.4356 64.4633 14.0181 64.5896 16.5994 64.7376C15.845 62.7876 14.711 60.4831 13.8567 58.5362L11.357 52.9045C10.7628 51.5595 10.1503 50.1019 9.51297 48.7864C10.5257 48.3128 12.1415 47.4082 13.142 47.1229Z" fill="#2A1F20" id="Vector_4" />
          <path d="M17.4884 54.0019C17.8945 54.3725 18.2948 54.7498 18.689 55.1332C18.8868 54.8926 19.0926 54.6142 19.285 54.3652C19.4315 55.2109 19.5319 56.1108 19.7308 56.9327C20.0476 56.4317 20.233 55.8107 20.4258 55.2471L20.8847 55.73C21.242 55.4888 21.5802 55.2088 21.9134 54.9356C21.9752 55.4836 21.8692 56.0167 22.089 56.3939C22.2416 56.529 22.4175 56.5135 22.6255 56.528C22.1542 57.254 21.7762 57.9542 21.3849 58.7259C21.5582 58.9872 21.7634 59.2667 21.9454 59.5254C21.2295 59.7107 20.5289 59.8862 19.8234 60.1092C20.1133 61.2866 20.6714 63.0849 21.0685 64.239L20.4691 64.5226C20.289 63.411 19.7496 61.4558 19.4679 60.3007C18.9956 60.5667 18.0794 61.2415 17.5945 61.5733C17.5915 61.239 17.5675 60.9678 17.5374 60.6355C16.9732 60.3768 15.9465 60.1154 15.3341 59.9477L15.7068 59.467C15.4546 59.0819 15.15 58.6638 14.8848 58.2824C15.2845 58.2228 15.5857 58.1664 15.9792 58.0764C16.0231 57.8471 16.04 57.5853 16.0619 57.3508C16.3396 57.4962 17.161 57.9972 17.4486 57.8834C17.4633 57.5159 16.5882 56.1652 16.356 55.7786C16.6254 55.8433 16.9483 55.8925 17.2247 55.9416C17.3405 55.3837 17.4175 54.5867 17.4884 54.0019Z" fill="#F85452" id="Vector_5" />
          <path d="M26.2508 69.8476C26.3672 70.0354 26.3233 70.4117 26.3132 70.6533C25.7837 70.909 25.1627 71.1155 24.5949 71.2682C24.1405 71.1015 22.6773 70.4324 22.2439 70.1891C23.5415 70.0499 24.9441 69.9583 26.2508 69.8476Z" fill="#2A1F20" id="Vector_6" />
          <path d="M52.3629 49.1114C53.491 48.467 55.4098 47.616 56.6279 47.0314L65.3302 42.8726L74.1303 38.6499C78.7306 36.4228 83.407 34.1837 88.3044 32.6762C90.2423 32.0797 94.4235 31.1391 96.2118 32.0843C96.5347 32.156 97.548 32.454 97.7979 32.6331C98.9762 32.6483 102.267 32.5615 102.269 34.299C102.27 35.3021 101.03 36.835 100.346 37.4892C100.282 37.5508 100.214 37.6095 100.145 37.6652C96.8965 38.1111 95.4387 38.5941 92.2801 39.6463C86.5124 41.5675 81.2311 44.2233 75.7438 46.8118L69.9264 49.5703C69.2231 49.9082 68.0407 50.4249 67.4156 50.7789C66.0391 54.535 61.9656 49.2539 64.1519 46.3769C62.3848 46.911 61.1185 47.3792 59.4264 48.1245C58.3547 48.5964 56.9725 49.2531 55.9112 49.6332C54.8085 49.4671 53.4336 49.3129 52.3629 49.1114Z" fill="#FAF6F5" id="Vector_7" />
          <path d="M96.2157 32.0876C96.5386 32.1594 97.5518 32.4574 97.8017 32.6365C97.0545 32.7705 96.4371 32.9775 95.7116 33.126C95.2749 32.9842 95.411 33.0134 95.1109 33.2697C94.9846 33.3008 94.8785 33.327 94.7931 33.3481C94.6275 33.6253 94.4977 33.8165 94.3098 34.0787L93.6858 33.7963C93.2713 33.8452 92.3797 33.9832 92.1897 33.529C91.9253 32.8956 93.6247 32.6071 93.9926 32.4935C94.1701 32.4387 94.2105 32.4456 94.3347 32.5322L94.3781 32.516L94.3331 32.2607L94.3916 32.1827C95.1486 32.1787 95.4591 32.1679 96.2157 32.0876Z" fill="#2A1F20" id="Vector_8" />
          <path d="M65.2421 46.8322C66.7361 47.0821 67.623 50.5916 66.3956 51.1909C64.8675 50.8678 64.0012 47.5214 65.2421 46.8322Z" fill="#2A1F20" id="Vector_9" />
          <path d="M76.985 52.3836C77.5977 52.2837 78.023 52.2852 78.5483 52.6837C79.3369 53.2809 79.8456 54.4231 79.9744 55.381C80.1074 56.3659 79.9786 57.5018 78.9664 57.9526C78.2911 58.0069 77.7679 57.7761 77.3275 57.2524C76.2967 56.0269 75.6209 53.5961 76.985 52.3836Z" fill="#FAF6F5" id="Vector_10" />
          <path d="M77.8252 52.8745C79.2679 52.8838 80.2583 56.2783 79.0961 57.1109C77.5918 56.9893 76.7245 53.8164 77.8252 52.8745Z" fill="#2A1F20" id="Vector_11" />
        </g>
        <defs>
          <clipPath id="clip0_0_30731">
            <rect fill="white" height="104.953" width="105.978" />
          </clipPath>
        </defs>
      </svg>
    </div>
{/snippet}

{#snippet Frame1171275483Mobile()}
    <div class="[word-break:break-word] absolute border-[#faf6f5] border-solid border-t content-stretch flex flex-col font-['Fragment_Mono:Regular',monospace] items-center leading-[0] left-0 not-italic py-[4.264px] text-[#faf6f5] text-center top-[128.09px] tracking-[0.1em] uppercase w-[122.603px]" data-node-id="64:48303">
      <div class="flex flex-col justify-center mb-[-2px] relative shrink-0 text-[17.058px] w-full" data-node-id="64:48304">
        <p class="leading-[1.2]">HOME</p>
      </div>
      <div class="flex flex-col justify-center relative shrink-0 text-[8.529px] w-full" data-node-id="64:48305">
        <p class="leading-[1.2]">JAN.3</p>
      </div>
    </div>
{/snippet}

{#snippet Frame1171275484Mobile()}
    <div class="absolute bg-[#0a58ea] content-stretch flex items-center justify-center left-[99.8px] p-[4px] top-[3.09px]" data-node-id="64:48306">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[#faf6f5] text-[8.529px] text-center tracking-[0.1em] uppercase whitespace-nowrap" data-node-id="64:48307">
        <p class="leading-[1.2]">09</p>
      </div>
    </div>
{/snippet}

{#snippet EditTextVibrantOrangeMobile1()}
    <div class="-translate-x-1/2 -translate-y-1/2 absolute bg-[#f85452] h-[164.182px] left-[calc(50%+0.5px)] overflow-clip top-1/2 w-[122.603px]" data-name="Edit text/Vibrant orange" data-node-id="64:48290">
      {@render CopyOfPhotoToVectorCopyOfPhotoToVector202611262137151Mobile()}
      {@render Frame1171275483Mobile()}
      {@render Frame1171275484Mobile()}
    </div>
{/snippet}

{#snippet BasicStampMobile()}
    <div class="h-[200px] relative shrink-0 w-[158px]" data-name="Basic stamp" data-node-id="64:48286">
      <div class="-translate-y-1/2 absolute aspect-[158/200] drop-shadow-[0px_0px_8px_#00000040] left-0 right-0 top-1/2" data-name="Basic stamp border color/vibrant blue" data-node-id="64:48287">
        <svg class="absolute block inset-0 size-full" fill="none" height="200" preserveAspectRatio="none" viewBox="0 0 158 200" width="158">
          <path d="M157.891 11.1534V0H150.007C150.007 4.04392 146.719 7.32688 142.646 7.32688C138.574 7.32688 135.285 4.04392 135.285 0H128.752C128.752 4.04392 125.464 7.32688 121.391 7.32688C117.319 7.32688 114.03 4.04392 114.03 0H107.497C107.497 4.04392 104.208 7.32688 100.136 7.32688C96.0631 7.32688 92.7746 4.04392 92.7746 0H86.2412C86.2412 4.04392 82.9527 7.32688 78.8802 7.32688C74.8077 7.32688 71.5192 4.04392 71.5192 0H64.9858C64.9858 4.04392 61.6973 7.32688 57.6248 7.32688C53.5523 7.32688 50.2638 4.04392 50.2638 0H43.7304C43.7304 4.04392 40.4419 7.32688 36.3694 7.32688C32.2969 7.32688 29.0084 4.04392 29.0084 0H22.475C22.475 4.04392 19.1865 7.32688 15.1358 7.32688C11.085 7.32688 7.88367 4.04392 7.88367 0H0V11.1534C4.05072 11.1534 7.36099 14.4364 7.36099 18.4803C7.36099 22.5242 4.0725 25.8072 0 25.8072V31.5034C4.05072 31.5034 7.36099 34.7864 7.36099 38.8303C7.36099 42.8742 4.0725 46.1572 0 46.1572V51.8535C4.05072 51.8535 7.36099 55.1364 7.36099 59.1803C7.36099 63.2243 4.0725 66.5072 0 66.5072V72.2035C4.05072 72.2035 7.36099 75.4865 7.36099 79.5304C7.36099 83.5743 4.0725 86.879 0 86.879V92.5753C4.05072 92.5753 7.36099 95.8582 7.36099 99.9239C7.36099 103.99 4.0725 107.273 0 107.273V112.969C4.05072 112.969 7.36099 116.252 7.36099 120.317C7.36099 124.383 4.0725 127.666 0 127.666V133.362C4.05072 133.362 7.36099 136.645 7.36099 140.711C7.36099 144.777 4.0725 148.06 0 148.06V153.756C4.05072 153.756 7.36099 157.039 7.36099 161.104C7.36099 165.17 4.0725 168.453 0 168.453V174.149C4.05072 174.149 7.36099 177.432 7.36099 181.498C7.36099 185.564 4.0725 188.847 0 188.847V200H7.88367C7.88367 195.956 11.1722 192.651 15.2447 192.651C19.3172 192.651 22.5839 195.934 22.5839 200H29.1173C29.1173 195.956 32.4058 192.651 36.4783 192.651C40.5508 192.651 43.8393 195.934 43.8393 200H50.3727C50.3727 195.956 53.6612 192.651 57.7337 192.651C61.8062 192.651 65.0947 195.934 65.0947 200H71.6281C71.6281 195.956 74.9166 192.651 78.9891 192.651C83.0616 192.651 86.3501 195.934 86.3501 200H92.8835C92.8835 195.956 96.172 192.651 100.245 192.651C104.317 192.651 107.606 195.934 107.606 200H114.139C114.139 195.956 117.427 192.651 121.5 192.651C125.572 192.651 128.861 195.934 128.861 200H135.394C135.394 195.956 138.683 192.651 142.755 192.651C146.828 192.651 150.116 195.934 150.116 200H158V188.847C153.949 188.847 150.639 185.564 150.639 181.498C150.639 177.432 153.928 174.149 158 174.149V168.453C153.949 168.453 150.639 165.17 150.639 161.104C150.639 157.039 153.928 153.756 158 153.756V148.06C153.949 148.06 150.639 144.777 150.639 140.711C150.639 136.645 153.928 133.362 158 133.362V127.666C153.949 127.666 150.639 124.383 150.639 120.317C150.639 116.252 153.928 112.969 158 112.969V107.273C153.949 107.273 150.639 103.99 150.639 99.9239C150.639 95.8582 153.928 92.5753 158 92.5753V86.879C153.949 86.879 150.639 83.596 150.639 79.5304C150.639 75.4647 153.928 72.2035 158 72.2035V66.5072C153.949 66.5072 150.639 63.2243 150.639 59.1803C150.639 55.1364 153.928 51.8535 158 51.8535V46.1572C153.949 46.1572 150.639 42.8742 150.639 38.8303C150.639 34.7864 153.928 31.5034 158 31.5034V25.8072C153.949 25.8072 150.639 22.5242 150.639 18.4803C150.639 14.4364 153.928 11.1534 158 11.1534H157.891Z" fill="#FAF6F5" id="Stamp frame - vibrant blue" />
        </svg>
      </div>
      <div class="-translate-x-1/2 -translate-y-1/2 absolute bg-[#faf6f5] h-[160px] left-[calc(50%+0.5px)] top-1/2 w-[121px]" data-name="stamp background color" data-node-id="64:48288"></div>
      {@render EditTextVibrantOrangeMobile()}
      {@render EditTextVibrantOrangeMobile1()}
    </div>
{/snippet}

{#snippet Component16Mobile()}
    <div aria-label="Woman gazing through two glasses of water" class="h-[400px] min-w-[360px] relative shrink-0 w-full" data-name="16" data-node-id="64:47793" data-appear="true" data-site-hover="stamp">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <div class="flex flex-col items-center justify-center min-w-[inherit] size-full">
        <div class="content-stretch flex flex-col gap-[4px] items-center justify-center min-w-[inherit] pb-[50px] pt-[21px] px-[13px] relative size-full">
          {@render Frame1171275482Mobile()}
          {@render BasicStampMobile()}
        </div>
      </div>
    </div>
{/snippet}

{#snippet TextBlock1Mobile()}
    <div class="content-stretch flex flex-[1_0_50px] flex-col gap-[12px] items-start max-w-[311px] min-w-[311px] p-[24px] relative" data-name="Text block 1" data-node-id="64:47969">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <h5 class="[word-break:break-word] block font-['Rubik:ExtraBold',sans-serif] font-extrabold leading-[1.2] relative shrink-0 text-[#f85452] text-[13px] tracking-[-0.04em] uppercase whitespace-nowrap" data-node-id="64:47970">
        At a glance
      </h5>
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] min-w-full not-italic relative shrink-0 text-[#f85452] text-[12px] tracking-[-0.02em] w-[min-content]" data-node-id="64:47971">
        <p class="leading-[1.2]">Once last quick sleep with a 6:15am rush to the airport and back to Calgary</p>
      </div>
    </div>
{/snippet}

{#snippet Frame1171275486Mobile()}
    <div class="content-start flex flex-wrap gap-y-[24px] items-start relative shrink-0 w-full" data-node-id="64:47968">
      {@render TextBlock1Mobile()}
    </div>
{/snippet}

{#snippet PrimaryButtonMobile1()}
    <div class="bg-[#f85452] flex-[1_0_0] h-[56px] min-w-px relative" role="button" tabindex={0} data-name="Primary button" data-node-id="64:47980" data-site-hover="button">
      <div class="flex flex-row items-center justify-center overflow-clip rounded-[inherit] size-full">
        <div class="content-stretch flex items-center justify-center px-[12px] py-[8px] relative size-full">
          <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[16px] text-center text-white tracking-[-0.005em] whitespace-nowrap" data-node-id="64:47981">
            <p class="leading-[1.45]">Back</p>
          </div>
        </div>
      </div>
    </div>
{/snippet}

{#snippet ButtonsMobile1()}
    <nav class="block content-stretch cursor-pointer flex items-center size-full" data-name="Buttons" data-node-id="64:47979">
      {@render PrimaryButtonMobile1()}
    </nav>
{/snippet}

{#snippet Frame1171275487Mobile()}
    <div class="content-stretch flex items-start relative shrink-0 w-full" data-node-id="64:47978">
      <a class="block flex-[1_0_0] min-w-px relative" href="/jan2" target="_self">
        {@render ButtonsMobile1()}
      </a>
    </div>
{/snippet}

{#snippet FeatureGallery1Mobile()}
    <section class="relative shrink-0 w-full" data-name="Feature gallery 1" data-node-id="64:47792">
      <div class="flex flex-col items-center justify-center size-full">
        <div class="content-stretch flex flex-col gap-[48px] items-center justify-center pb-[24px] pt-[120px] px-[24px] relative size-full">
          {@render Component16Mobile()}
          {@render Frame1171275486Mobile()}
          {@render Frame1171275487Mobile()}
        </div>
      </div>
    </section>
{/snippet}

{#snippet TextMobile()}
    <div class="content-stretch flex flex-[1_0_0] h-[40px] items-center justify-center min-w-px relative" data-name="text" data-node-id="64:47990">
      <div class="[word-break:break-word] flex flex-[1_0_0] flex-col font-['Fragment_Mono:Regular',monospace] h-full justify-center leading-[0] min-w-px not-italic relative text-[#f85452] text-[16px] text-center tracking-[-0.02em] uppercase" data-node-id="64:47991">
        <p class="leading-[1.1]">VIEW FULL ITINERARY</p>
      </div>
    </div>
{/snippet}

{#snippet InnerMobile()}
    <a class="cursor-pointer relative shrink-0 w-full" href="https://figma.com/sites" target="_blank" data-name="inner" data-node-id="64:47986" rel="noopener noreferrer">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <div class="flex flex-row items-center size-full">
        <div class="content-stretch flex items-center justify-between px-px py-[2px] relative size-full">
          {@render TextMobile()}
        </div>
      </div>
    </a>
{/snippet}

{#snippet ContentMobile()}
    <div class="content-stretch flex flex-col items-center relative shrink-0 w-full" data-name="Content" data-node-id="64:47993">
      <div class="[word-break:break-word] flex flex-col font-['cinema_sunday:Regular',Georgia,serif] justify-center leading-[0] not-italic relative shrink-0 text-[#f85452] text-[48px] text-center tracking-[0.1em] uppercase w-full" data-node-id="64:47994">
        <p class="leading-[1.2]">MoNTREAL</p>
      </div>
    </div>
{/snippet}

{#snippet BaseMobile()}
    <div class="[word-break:break-word] content-stretch flex font-['Fragment_Mono:Regular',monospace] items-start justify-between leading-[0] not-italic relative shrink-0 text-[#f85452] text-[20px] tracking-[-0.04em] uppercase w-full" data-name="Base" data-node-id="64:47995">
      <div class="flex flex-[1_0_0] flex-col justify-center min-w-px relative" data-node-id="64:47996">
        <p class="leading-[1.2]">JAY & ALLYSSA</p>
      </div>
      <div class="flex flex-[1_0_0] flex-col justify-center min-w-px relative text-right" data-node-id="64:47997">
        <p class="leading-[1.2]">2026-2027</p>
      </div>
    </div>
{/snippet}

{#snippet FooterMobile1()}
    <div class="content-stretch flex flex-col gap-[40px] items-start relative shrink-0 w-full" data-name="Footer" data-node-id="64:47992">
      {@render ContentMobile()}
      {@render BaseMobile()}
    </div>
{/snippet}

{#snippet FooterMobile()}
    <footer class="max-w-[1500px] relative shrink-0 w-full" data-name="Footer" data-node-id="64:47985">
      <div class="flex flex-col items-center max-w-[inherit] size-full">
        <div class="content-stretch flex flex-col gap-[43px] items-center max-w-[inherit] px-[24px] relative size-full">
          {@render InnerMobile()}
          {@render FooterMobile1()}
        </div>
      </div>
    </footer>
{/snippet}

{#snippet MobileMobile()}
    <div class="bg-[#fdf9f6] content-stretch flex flex-col items-center pb-[10px] pt-[22px] px-[10px] relative size-full" data-breakpoint="true" data-breakpoint-id="node-64_47791" data-height="1080" data-name="Mobile" data-node-id="64:47791" data-width="375">
      {@render Header1Mobile()}
      {@render FeatureGallery1Mobile()}
      {@render FooterMobile()}
    </div>
{/snippet}

{#snippet Frame1171275481Tablet()}
    <div class="content-stretch flex gap-[10px] h-[54px] items-center justify-center relative shrink-0" data-node-id="64:47784">
      <div class="[word-break:break-word] flex flex-col font-['Casual_Human:Regular',cursive] justify-end leading-[0] not-italic relative shrink-0 text-[#f85452] text-[55.008px] text-left tracking-[-0.02em] w-[393.777px]" data-node-id="64:47786">
        <p class="leading-[1.4]">JAY & ALLYSSA</p>
      </div>
    </div>
{/snippet}

{#snippet CompanyTablet()}
    <div class="content-stretch flex h-[56px] items-center relative shrink-0 w-[124px]" data-name="Company" data-node-id="64:47783">
      {@render Frame1171275481Tablet()}
    </div>
{/snippet}

{#snippet Frame1171275480Tablet()}
    <a class="content-stretch cursor-pointer flex items-start relative shrink-0 w-[339.5px]" href="/" target="_self" data-node-id="64:47781">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] mr-[-38px] not-italic relative shrink-0 text-[#f85452] text-[16px] text-left tracking-[-0.02em] whitespace-nowrap" data-node-id="64:47782">
        <h2 class="block leading-[1.2] mb-0 whitespace-pre">Created </h2>
        <h2 class="block leading-[1.2] whitespace-pre">by:</h2>
      </div>
      {@render CompanyTablet()}
    </a>
{/snippet}

{#snippet PrimaryButtonTablet()}
    <a class="bg-[#f85452] content-stretch cursor-pointer flex gap-[8px] h-[56px] items-center justify-center overflow-clip px-[12px] py-[8px] relative shrink-0" data-name="Primary button" data-node-id="64:47788" href="/#itinerary" data-site-hover="button">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[16px] text-center text-white tracking-[-0.005em] whitespace-nowrap" data-node-id="64:47790">
        <p class="leading-[1.45]">Full Itinerary</p>
      </div>
    </a>
{/snippet}

{#snippet ButtonsTablet()}
    <nav class="content-stretch flex items-center relative shrink-0" data-name="Buttons" data-node-id="64:47787">
      {@render PrimaryButtonTablet()}
    </nav>
{/snippet}

{#snippet MenuTablet()}
    <div class="backdrop-blur-[35px] content-stretch flex gap-[120px] items-center pl-[16px] pr-[8px] py-[8px] relative shrink-0" data-name="Menu" data-node-id="64:47780">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      {@render Frame1171275480Tablet()}
      {@render ButtonsTablet()}
    </div>
{/snippet}

{#snippet Header1Tablet()}
    <header class="content-stretch fixed flex items-center justify-center left-0 p-[24px] top-0 w-[798px] z-[9999]" data-name="Header 1" data-node-id="64:47779">
      {@render MenuTablet()}
    </header>
{/snippet}

{#snippet Frame1171275482Tablet()}
    <div class="absolute content-stretch flex items-center justify-center left-0 py-[8px] top-[360px] w-[716px]" data-node-id="64:47575">
      <div aria-hidden="true" class="absolute border-[#f85452] border-solid border-t inset-0 pointer-events-none"></div>
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[#f85452] text-[20px] text-center tracking-[-0.04em] uppercase w-[413.332px]" data-node-id="64:47576">
        <p class="leading-[1.2]">Home Jan.3</p>
      </div>
    </div>
{/snippet}

{#snippet EditTextVibrantOrangeTablet()}
    <div class="-translate-x-1/2 -translate-y-1/2 absolute h-[170.579px] left-[calc(50%+0.5px)] top-1/2 w-[129px]" data-name="Edit text/Vibrant orange" data-node-id="64:48267">
      <div aria-hidden="true" class="absolute border-[#f85452] border-[1.066px] border-solid inset-0 pointer-events-none"></div>
    </div>
{/snippet}

{#snippet CopyOfPhotoToVectorCopyOfPhotoToVector202611262137151Tablet()}
    <div class="absolute h-[104.953px] left-[8.31px] top-[15.09px] w-[105.978px]" data-name="Copy of Photo to vector_Copy of Photo to vector_2026-11-26_21-37-15 1" data-node-id="64:48269">
      <svg class="absolute block inset-0 size-full" fill="none" height="104.953" preserveAspectRatio="none" viewBox="0 0 105.978 104.953" width="105.978">
        <g clip-path="url(#clip0_0_30731)" id="Copy of Photo to vector_Copy of Photo to vector_2026-11-26_21-37-15 1">
          <path d="M-0.000746101 0H105.977V104.953H-0.000746101V0Z" fill="#F85452" id="Vector" />
          <path d="M52.3628 49.1114C53.4909 48.467 55.4097 47.616 56.6278 47.0314L65.3301 42.8726L74.1302 38.6499C78.7306 36.4228 83.4069 34.1837 88.3043 32.6762C90.2422 32.0797 94.4234 31.1391 96.2118 32.0843C96.5347 32.156 97.5479 32.454 97.7978 32.6331C98.9761 32.6484 102.267 32.5615 102.269 34.299C102.27 35.3021 101.03 36.835 100.346 37.4892C100.282 37.5508 100.214 37.6095 100.145 37.6652C99.8082 38.1132 98.9813 38.8444 98.5419 39.215C94.9274 42.2654 90.6251 44.3068 86.3876 46.3334L77.8126 50.3925L74.6591 51.8583C73.0705 52.5974 72.7015 52.5151 71.9336 54.1939C72.7646 53.8234 76.1008 52.4116 76.982 52.38C77.5947 52.2801 78.0201 52.2817 78.5453 52.6802C79.3339 53.2774 79.8426 54.4196 79.9715 55.3775C80.1044 56.3623 79.9756 57.4983 78.9634 57.949L78.9707 58.0225C77.5192 58.8371 75.8643 59.5114 74.315 60.1226C73.1765 60.5724 72.0609 60.9377 70.8231 60.7607C71.0916 62.924 71.0026 62.584 68.9974 63.5098C68.6414 63.6744 68.2492 63.8374 67.9014 64.018C67.0166 63.4658 66.0101 62.8055 65.1138 62.3045C64.5788 62.5068 62.7272 63.4099 62.364 63.3887L62.2998 63.3219C62.3159 62.8303 63.2789 61.9132 63.5267 61.4718C63.5076 61.4376 63.489 61.4035 63.4698 61.3693C63.2633 61.2684 63.2509 61.242 63.0041 61.3228C62.4059 61.5173 61.1992 62.3123 60.5787 62.0509C60.5854 61.7083 61.5133 60.8249 61.6281 60.4331C60.9901 60.3974 59.7606 61.4609 58.2309 61.4956C58.5513 60.989 58.9047 60.6034 59.2819 60.1423C57.5857 60.7706 56.1673 61.4009 54.3923 61.8925C53.5101 62.1373 52.3266 62.3795 51.5206 62.6507C51.0078 62.823 49.7377 63.5124 49.1878 63.7872C48.0319 64.3611 46.8647 64.9123 45.6871 65.4396C41.3744 67.3022 36.8312 68.5763 32.1794 69.2294C31.553 69.3231 29.7927 69.5751 29.1804 69.5669C28.2879 69.7516 27.0508 69.6947 26.2503 69.8427C26.3667 70.0306 26.3229 70.4068 26.3127 70.6485C25.7832 70.9041 25.1623 71.1106 24.5944 71.2633C24.1401 71.0966 22.6769 70.4275 22.2434 70.1843C20.007 70.1827 16.3035 71.3953 15.9742 68.2741C14.7574 67.8766 13.0268 67.4678 11.7593 67.1247C9.14541 66.4022 6.52747 65.6953 3.90561 65.0028C4.25931 64.8284 5.36503 64.2949 5.69605 64.2685C6.61896 64.195 7.90581 64.3171 8.85226 64.359C11.4356 64.4641 14.0181 64.5904 16.5994 64.7384C15.845 62.7884 14.711 60.4839 13.8567 58.5369L11.357 52.9053C10.7628 51.5603 10.1503 50.1027 9.51297 48.7871C10.5257 48.3135 12.1415 47.409 13.142 47.1237C13.6167 47.3396 15.3744 48.714 15.9065 49.1091C18.1457 50.7504 20.3762 52.4033 22.5981 54.0682C23.8963 55.0292 25.2334 56.0523 26.5988 56.9093C27.5605 57.4833 28.5149 57.6608 29.6031 57.6489C31.5954 57.6261 33.9068 57.0035 35.8476 57.0149C36.0625 56.9554 37.0671 56.4456 37.328 56.3173L40.9807 54.5137C41.4214 54.2959 42.3981 53.7799 42.8154 53.6464C42.363 53.4249 39.8515 52.7055 39.209 52.499C38.6759 52.7324 36.3141 53.8648 35.855 53.5527C35.8745 53.2603 36.6912 52.1652 36.9162 51.8407C35.777 51.4156 34.1658 50.9824 32.9754 50.6207L25.3954 48.3417C24.209 47.9916 22.9684 47.7184 21.8107 47.2859C21.4244 47.1416 21.0121 46.9436 20.6888 46.6848C20.2777 46.3558 17.0476 41.5509 16.6747 40.8856C17.0746 40.7736 17.3175 40.7325 17.7261 40.6968C18.198 40.9497 18.9191 41.548 19.355 41.8962L21.7122 43.7906C22.2049 44.1869 22.9822 44.8215 23.5702 45.0433C24.7472 45.4874 26.3526 45.6197 27.6222 45.778C28.8514 45.9302 30.0798 46.0889 31.3073 46.254L44.3233 48.0219L49.6529 48.7583C50.3345 48.8533 51.7745 49.0953 52.3628 49.1114Z" fill="#2A1F20" id="Vector_2" />
          <path d="M13.142 47.1229C13.6167 47.3388 15.3744 48.7133 15.9065 49.1083C18.1457 50.7497 20.3762 52.4025 22.5981 54.0674C23.8963 55.0284 25.2334 56.0516 26.5988 56.9086C27.5605 57.4825 28.5149 57.66 29.6031 57.6481C31.5954 57.6253 33.9068 57.0028 35.8476 57.0141C36.0625 56.9546 37.0671 56.4449 37.328 56.3165L40.9807 54.513C41.4214 54.2951 42.3981 53.7791 42.8154 53.6456C42.5778 54.13 41.986 54.7717 41.9246 55.2587C42.2764 55.6862 44.8849 54.3789 45.3713 54.1709C46.2355 54.5207 46.8081 54.7774 47.625 55.238C47.2367 55.7768 46.7686 56.4174 46.4519 57.0022C47.4733 56.9282 48.128 56.6415 49.0804 56.2876L51.5203 57.9949C50.8977 58.3525 49.9769 58.7509 49.304 59.0646L45.4032 60.8769C39.9145 63.4247 34.1154 66.063 29.1804 69.5661C28.2879 69.7508 27.0508 69.6939 26.2503 69.8419C26.3667 70.0298 26.3229 70.406 26.3127 70.6477C25.7832 70.9034 25.1623 71.1098 24.5944 71.2625C24.1401 71.0959 22.6769 70.4267 22.2434 70.1835C20.007 70.1819 16.3035 71.3945 15.9742 68.2733C14.7574 67.8759 13.0268 67.467 11.7593 67.1239C9.14541 66.4015 6.52747 65.6945 3.90561 65.0021C4.25931 64.8277 5.36503 64.2941 5.69605 64.2677C6.61896 64.1942 7.90581 64.3164 8.85226 64.3583C11.4356 64.4633 14.0181 64.5896 16.5994 64.7376C15.845 62.7876 14.711 60.4831 13.8567 58.5362L11.357 52.9045C10.7628 51.5595 10.1503 50.1019 9.51297 48.7864C10.5257 48.3128 12.1415 47.4082 13.142 47.1229Z" fill="#FAF6F5" id="Vector_3" />
          <path d="M13.142 47.1229C13.6167 47.3388 15.3744 48.7133 15.9065 49.1083C18.1457 50.7497 20.3762 52.4025 22.5981 54.0674C23.8963 55.0284 25.2334 56.0516 26.5988 56.9086C27.5605 57.4825 28.5149 57.66 29.6031 57.6481C31.5954 57.6253 33.9068 57.0028 35.8476 57.0141C35.101 57.4307 34.2104 57.836 33.4304 58.2174L29.19 60.2916L24.0607 62.7964C23.1031 63.2632 22.0345 63.8092 21.0682 64.2351L20.4688 64.5187C20.2136 64.6543 19.9454 64.7914 19.6947 64.9322C20.6072 64.9953 21.5209 65.0404 22.4353 65.0673C22.1128 65.7256 21.6462 66.3192 20.989 66.6535C19.6967 67.3102 18.1213 67.9597 16.7496 68.4255L16.6811 68.4477L15.9742 68.2733C14.7574 67.8759 13.0268 67.467 11.7593 67.1239C9.14541 66.4015 6.52747 65.6945 3.90561 65.0021C4.25931 64.8277 5.36503 64.2941 5.69605 64.2677C6.61896 64.1942 7.90581 64.3164 8.85226 64.3583C11.4356 64.4633 14.0181 64.5896 16.5994 64.7376C15.845 62.7876 14.711 60.4831 13.8567 58.5362L11.357 52.9045C10.7628 51.5595 10.1503 50.1019 9.51297 48.7864C10.5257 48.3128 12.1415 47.4082 13.142 47.1229Z" fill="#2A1F20" id="Vector_4" />
          <path d="M17.4884 54.0019C17.8945 54.3725 18.2948 54.7498 18.689 55.1332C18.8868 54.8926 19.0926 54.6142 19.285 54.3652C19.4315 55.2109 19.5319 56.1108 19.7308 56.9327C20.0476 56.4317 20.233 55.8107 20.4258 55.2471L20.8847 55.73C21.242 55.4888 21.5802 55.2088 21.9134 54.9356C21.9752 55.4836 21.8692 56.0167 22.089 56.3939C22.2416 56.529 22.4175 56.5135 22.6255 56.528C22.1542 57.254 21.7762 57.9542 21.3849 58.7259C21.5582 58.9872 21.7634 59.2667 21.9454 59.5254C21.2295 59.7107 20.5289 59.8862 19.8234 60.1092C20.1133 61.2866 20.6714 63.0849 21.0685 64.239L20.4691 64.5226C20.289 63.411 19.7496 61.4558 19.4679 60.3007C18.9956 60.5667 18.0794 61.2415 17.5945 61.5733C17.5915 61.239 17.5675 60.9678 17.5374 60.6355C16.9732 60.3768 15.9465 60.1154 15.3341 59.9477L15.7068 59.467C15.4546 59.0819 15.15 58.6638 14.8848 58.2824C15.2845 58.2228 15.5857 58.1664 15.9792 58.0764C16.0231 57.8471 16.04 57.5853 16.0619 57.3508C16.3396 57.4962 17.161 57.9972 17.4486 57.8834C17.4633 57.5159 16.5882 56.1652 16.356 55.7786C16.6254 55.8433 16.9483 55.8925 17.2247 55.9416C17.3405 55.3837 17.4175 54.5867 17.4884 54.0019Z" fill="#F85452" id="Vector_5" />
          <path d="M26.2508 69.8476C26.3672 70.0354 26.3233 70.4117 26.3132 70.6533C25.7837 70.909 25.1627 71.1155 24.5949 71.2682C24.1405 71.1015 22.6773 70.4324 22.2439 70.1891C23.5415 70.0499 24.9441 69.9583 26.2508 69.8476Z" fill="#2A1F20" id="Vector_6" />
          <path d="M52.3629 49.1114C53.491 48.467 55.4098 47.616 56.6279 47.0314L65.3302 42.8726L74.1303 38.6499C78.7306 36.4228 83.407 34.1837 88.3044 32.6762C90.2423 32.0797 94.4235 31.1391 96.2118 32.0843C96.5347 32.156 97.548 32.454 97.7979 32.6331C98.9762 32.6483 102.267 32.5615 102.269 34.299C102.27 35.3021 101.03 36.835 100.346 37.4892C100.282 37.5508 100.214 37.6095 100.145 37.6652C96.8965 38.1111 95.4387 38.5941 92.2801 39.6463C86.5124 41.5675 81.2311 44.2233 75.7438 46.8118L69.9264 49.5703C69.2231 49.9082 68.0407 50.4249 67.4156 50.7789C66.0391 54.535 61.9656 49.2539 64.1519 46.3769C62.3848 46.911 61.1185 47.3792 59.4264 48.1245C58.3547 48.5964 56.9725 49.2531 55.9112 49.6332C54.8085 49.4671 53.4336 49.3129 52.3629 49.1114Z" fill="#FAF6F5" id="Vector_7" />
          <path d="M96.2157 32.0876C96.5386 32.1594 97.5518 32.4574 97.8017 32.6365C97.0545 32.7705 96.4371 32.9775 95.7116 33.126C95.2749 32.9842 95.411 33.0134 95.1109 33.2697C94.9846 33.3008 94.8785 33.327 94.7931 33.3481C94.6275 33.6253 94.4977 33.8165 94.3098 34.0787L93.6858 33.7963C93.2713 33.8452 92.3797 33.9832 92.1897 33.529C91.9253 32.8956 93.6247 32.6071 93.9926 32.4935C94.1701 32.4387 94.2105 32.4456 94.3347 32.5322L94.3781 32.516L94.3331 32.2607L94.3916 32.1827C95.1486 32.1787 95.4591 32.1679 96.2157 32.0876Z" fill="#2A1F20" id="Vector_8" />
          <path d="M65.2421 46.8322C66.7361 47.0821 67.623 50.5916 66.3956 51.1909C64.8675 50.8678 64.0012 47.5214 65.2421 46.8322Z" fill="#2A1F20" id="Vector_9" />
          <path d="M76.985 52.3836C77.5977 52.2837 78.023 52.2852 78.5483 52.6837C79.3369 53.2809 79.8456 54.4231 79.9744 55.381C80.1074 56.3659 79.9786 57.5018 78.9664 57.9526C78.2911 58.0069 77.7679 57.7761 77.3275 57.2524C76.2967 56.0269 75.6209 53.5961 76.985 52.3836Z" fill="#FAF6F5" id="Vector_10" />
          <path d="M77.8252 52.8745C79.2679 52.8838 80.2583 56.2783 79.0961 57.1109C77.5918 56.9893 76.7245 53.8164 77.8252 52.8745Z" fill="#2A1F20" id="Vector_11" />
        </g>
        <defs>
          <clipPath id="clip0_0_30731">
            <rect fill="white" height="104.953" width="105.978" />
          </clipPath>
        </defs>
      </svg>
    </div>
{/snippet}

{#snippet Frame1171275483Tablet()}
    <div class="[word-break:break-word] absolute border-[#faf6f5] border-solid border-t content-stretch flex flex-col font-['Fragment_Mono:Regular',monospace] items-center leading-[0] left-0 not-italic py-[4.264px] text-[#faf6f5] text-center top-[128.09px] tracking-[0.1em] uppercase w-[122.603px]" data-node-id="64:48281">
      <div class="flex flex-col justify-center mb-[-2px] relative shrink-0 text-[17.058px] w-full" data-node-id="64:48282">
        <p class="leading-[1.2]">HOME</p>
      </div>
      <div class="flex flex-col justify-center relative shrink-0 text-[8.529px] w-full" data-node-id="64:48283">
        <p class="leading-[1.2]">JAN.3</p>
      </div>
    </div>
{/snippet}

{#snippet Frame1171275484Tablet()}
    <div class="absolute bg-[#0a58ea] content-stretch flex items-center justify-center left-[99.8px] p-[4px] top-[3.09px]" data-node-id="64:48284">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[#faf6f5] text-[8.529px] text-center tracking-[0.1em] uppercase whitespace-nowrap" data-node-id="64:48285">
        <p class="leading-[1.2]">09</p>
      </div>
    </div>
{/snippet}

{#snippet EditTextVibrantOrangeTablet1()}
    <div class="-translate-x-1/2 -translate-y-1/2 absolute bg-[#f85452] h-[164.182px] left-[calc(50%+0.5px)] overflow-clip top-1/2 w-[122.603px]" data-name="Edit text/Vibrant orange" data-node-id="64:48268">
      {@render CopyOfPhotoToVectorCopyOfPhotoToVector202611262137151Tablet()}
      {@render Frame1171275483Tablet()}
      {@render Frame1171275484Tablet()}
    </div>
{/snippet}

{#snippet BasicStampTablet()}
    <div class="h-[200px] relative shrink-0 w-[158px]" data-name="Basic stamp" data-node-id="64:48264">
      <div class="-translate-y-1/2 absolute aspect-[158/200] drop-shadow-[0px_0px_8px_#00000040] left-0 right-0 top-1/2" data-name="Basic stamp border color/vibrant blue" data-node-id="64:48265">
        <svg class="absolute block inset-0 size-full" fill="none" height="200" preserveAspectRatio="none" viewBox="0 0 158 200" width="158">
          <path d="M157.891 11.1534V0H150.007C150.007 4.04392 146.719 7.32688 142.646 7.32688C138.574 7.32688 135.285 4.04392 135.285 0H128.752C128.752 4.04392 125.464 7.32688 121.391 7.32688C117.319 7.32688 114.03 4.04392 114.03 0H107.497C107.497 4.04392 104.208 7.32688 100.136 7.32688C96.0631 7.32688 92.7746 4.04392 92.7746 0H86.2412C86.2412 4.04392 82.9527 7.32688 78.8802 7.32688C74.8077 7.32688 71.5192 4.04392 71.5192 0H64.9858C64.9858 4.04392 61.6973 7.32688 57.6248 7.32688C53.5523 7.32688 50.2638 4.04392 50.2638 0H43.7304C43.7304 4.04392 40.4419 7.32688 36.3694 7.32688C32.2969 7.32688 29.0084 4.04392 29.0084 0H22.475C22.475 4.04392 19.1865 7.32688 15.1358 7.32688C11.085 7.32688 7.88367 4.04392 7.88367 0H0V11.1534C4.05072 11.1534 7.36099 14.4364 7.36099 18.4803C7.36099 22.5242 4.0725 25.8072 0 25.8072V31.5034C4.05072 31.5034 7.36099 34.7864 7.36099 38.8303C7.36099 42.8742 4.0725 46.1572 0 46.1572V51.8535C4.05072 51.8535 7.36099 55.1364 7.36099 59.1803C7.36099 63.2243 4.0725 66.5072 0 66.5072V72.2035C4.05072 72.2035 7.36099 75.4865 7.36099 79.5304C7.36099 83.5743 4.0725 86.879 0 86.879V92.5753C4.05072 92.5753 7.36099 95.8582 7.36099 99.9239C7.36099 103.99 4.0725 107.273 0 107.273V112.969C4.05072 112.969 7.36099 116.252 7.36099 120.317C7.36099 124.383 4.0725 127.666 0 127.666V133.362C4.05072 133.362 7.36099 136.645 7.36099 140.711C7.36099 144.777 4.0725 148.06 0 148.06V153.756C4.05072 153.756 7.36099 157.039 7.36099 161.104C7.36099 165.17 4.0725 168.453 0 168.453V174.149C4.05072 174.149 7.36099 177.432 7.36099 181.498C7.36099 185.564 4.0725 188.847 0 188.847V200H7.88367C7.88367 195.956 11.1722 192.651 15.2447 192.651C19.3172 192.651 22.5839 195.934 22.5839 200H29.1173C29.1173 195.956 32.4058 192.651 36.4783 192.651C40.5508 192.651 43.8393 195.934 43.8393 200H50.3727C50.3727 195.956 53.6612 192.651 57.7337 192.651C61.8062 192.651 65.0947 195.934 65.0947 200H71.6281C71.6281 195.956 74.9166 192.651 78.9891 192.651C83.0616 192.651 86.3501 195.934 86.3501 200H92.8835C92.8835 195.956 96.172 192.651 100.245 192.651C104.317 192.651 107.606 195.934 107.606 200H114.139C114.139 195.956 117.427 192.651 121.5 192.651C125.572 192.651 128.861 195.934 128.861 200H135.394C135.394 195.956 138.683 192.651 142.755 192.651C146.828 192.651 150.116 195.934 150.116 200H158V188.847C153.949 188.847 150.639 185.564 150.639 181.498C150.639 177.432 153.928 174.149 158 174.149V168.453C153.949 168.453 150.639 165.17 150.639 161.104C150.639 157.039 153.928 153.756 158 153.756V148.06C153.949 148.06 150.639 144.777 150.639 140.711C150.639 136.645 153.928 133.362 158 133.362V127.666C153.949 127.666 150.639 124.383 150.639 120.317C150.639 116.252 153.928 112.969 158 112.969V107.273C153.949 107.273 150.639 103.99 150.639 99.9239C150.639 95.8582 153.928 92.5753 158 92.5753V86.879C153.949 86.879 150.639 83.596 150.639 79.5304C150.639 75.4647 153.928 72.2035 158 72.2035V66.5072C153.949 66.5072 150.639 63.2243 150.639 59.1803C150.639 55.1364 153.928 51.8535 158 51.8535V46.1572C153.949 46.1572 150.639 42.8742 150.639 38.8303C150.639 34.7864 153.928 31.5034 158 31.5034V25.8072C153.949 25.8072 150.639 22.5242 150.639 18.4803C150.639 14.4364 153.928 11.1534 158 11.1534H157.891Z" fill="#FAF6F5" id="Stamp frame - vibrant blue" />
        </svg>
      </div>
      <div class="-translate-x-1/2 -translate-y-1/2 absolute bg-[#faf6f5] h-[160px] left-[calc(50%+0.5px)] top-1/2 w-[121px]" data-name="stamp background color" data-node-id="64:48266"></div>
      {@render EditTextVibrantOrangeTablet()}
      {@render EditTextVibrantOrangeTablet1()}
    </div>
{/snippet}

{#snippet Component16Tablet()}
    <div aria-label="Woman gazing through two glasses of water" class="h-[400px] min-w-[360px] relative shrink-0 w-full" data-name="16" data-node-id="64:47574" data-appear="true" data-site-hover="stamp">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <div class="flex flex-col items-center justify-center min-w-[inherit] size-full">
        <div class="content-stretch flex flex-col gap-[4px] items-center justify-center min-w-[inherit] pb-[50px] pt-[21px] px-[13px] relative size-full">
          {@render Frame1171275482Tablet()}
          {@render BasicStampTablet()}
        </div>
      </div>
    </div>
{/snippet}

{#snippet TextBlock1Tablet()}
    <div class="content-stretch flex flex-[1_0_50px] flex-col gap-[12px] items-start min-w-[360px] p-[24px] relative" data-name="Text block 1" data-node-id="64:47750">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <h5 class="[word-break:break-word] block font-['Rubik:ExtraBold',sans-serif] font-extrabold leading-[1.2] relative shrink-0 text-[#f85452] text-[20px] tracking-[-0.04em] uppercase whitespace-nowrap" data-node-id="64:47751">
        At a glance
      </h5>
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] min-w-full not-italic relative shrink-0 text-[#f85452] text-[14px] tracking-[-0.02em] w-[min-content]" data-node-id="64:47752">
        <p class="leading-[1.2]">Once last quick sleep with a 6:15am rush to the airport and back to Calgary</p>
      </div>
    </div>
{/snippet}

{#snippet Frame1171275486Tablet()}
    <div class="content-start flex flex-wrap gap-y-[24px] items-start relative shrink-0 w-full" data-node-id="64:47749">
      {@render TextBlock1Tablet()}
    </div>
{/snippet}

{#snippet PrimaryButtonTablet1()}
    <div class="bg-[#f85452] flex-[1_0_0] h-[56px] min-w-px relative" role="button" tabindex={0} data-name="Primary button" data-node-id="64:47761" data-site-hover="button">
      <div class="flex flex-row items-center justify-center overflow-clip rounded-[inherit] size-full">
        <div class="content-stretch flex items-center justify-center px-[12px] py-[8px] relative size-full">
          <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[16px] text-center text-white tracking-[-0.005em] whitespace-nowrap" data-node-id="64:47762">
            <p class="leading-[1.45]">Back</p>
          </div>
        </div>
      </div>
    </div>
{/snippet}

{#snippet ButtonsTablet1()}
    <nav class="block content-stretch cursor-pointer flex items-center size-full" data-name="Buttons" data-node-id="64:47760">
      {@render PrimaryButtonTablet1()}
    </nav>
{/snippet}

{#snippet Frame1171275487Tablet()}
    <div class="content-stretch flex items-start relative shrink-0 w-full" data-node-id="64:47759">
      <a class="block flex-[1_0_0] min-w-px relative" href="/jan2" target="_self">
        {@render ButtonsTablet1()}
      </a>
    </div>
{/snippet}

{#snippet FeatureGallery1Tablet()}
    <section class="relative shrink-0 w-full" data-name="Feature gallery 1" data-node-id="64:47573">
      <div class="flex flex-col items-center justify-center size-full">
        <div class="content-stretch flex flex-col gap-[48px] items-center justify-center pb-[24px] pt-[120px] px-[32px] relative size-full">
          {@render Component16Tablet()}
          {@render Frame1171275486Tablet()}
          {@render Frame1171275487Tablet()}
        </div>
      </div>
    </section>
{/snippet}

{#snippet ArrowUpRightTablet()}
    <div class="h-[156px] relative shrink-0 w-[157px]" data-name="arrow-up-right" data-node-id="64:47768" data-site-hover="arrow">
      <svg class="absolute block inset-0 size-full" fill="none" height="156" preserveAspectRatio="none" viewBox="0 0 157 156" width="157">
        <g id="arrow-up-right">
          <path d="M45.793 110.5L109.165 47.5312" id="Vector" stroke="#F85452" stroke-linecap="square" stroke-width="2" />
          <path d="M45.793 45.5H111.21V110.5" id="Vector_2" stroke="#F85452" stroke-linecap="square" stroke-width="2" />
        </g>
      </svg>
    </div>
{/snippet}

{#snippet TextTablet()}
    <div class="flex-[1_0_0] h-[40px] min-w-px relative" data-name="text" data-node-id="64:47771">
      <div class="flex flex-row items-center justify-center size-full">
        <div class="content-stretch flex items-center justify-center pl-[157px] relative size-full">
          <div class="[word-break:break-word] flex flex-[1_0_0] flex-col font-['Fragment_Mono:Regular',monospace] h-full justify-center leading-[0] min-w-px not-italic relative text-[#f85452] text-[24px] text-center tracking-[-0.02em] uppercase" data-node-id="64:47772">
            <p class="leading-[1.1]">VIEW FULL ITINERARY</p>
          </div>
        </div>
      </div>
    </div>
{/snippet}

{#snippet InnerTablet()}
    <a class="cursor-pointer relative shrink-0 w-full" href="https://figma.com/sites" target="_blank" data-name="inner" data-node-id="64:47767" rel="noopener noreferrer">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <div class="flex flex-row items-center size-full">
        <div class="content-stretch flex items-center justify-between px-px py-[2px] relative size-full">
          {@render ArrowUpRightTablet()}
          {@render TextTablet()}
        </div>
      </div>
    </a>
{/snippet}

{#snippet ContentTablet()}
    <div class="content-stretch flex flex-col items-center relative shrink-0 w-full" data-name="Content" data-node-id="64:47774">
      <div class="[word-break:break-word] flex flex-col font-['cinema_sunday:Regular',Georgia,serif] justify-center leading-[0] not-italic relative shrink-0 text-[#f85452] text-[96px] text-center tracking-[0.1em] uppercase w-full" data-node-id="64:47775">
        <p class="leading-[1.2]">MoNTREAL</p>
      </div>
    </div>
{/snippet}

{#snippet BaseTablet()}
    <div class="[word-break:break-word] content-stretch flex font-['Fragment_Mono:Regular',monospace] items-start justify-between leading-[0] not-italic relative shrink-0 text-[#f85452] text-[20px] tracking-[-0.04em] uppercase w-full" data-name="Base" data-node-id="64:47776">
      <div class="flex flex-[1_0_0] flex-col justify-center min-w-px relative" data-node-id="64:47777">
        <p class="leading-[1.2]">JAY & ALLYSSA</p>
      </div>
      <div class="flex flex-[1_0_0] flex-col justify-center min-w-px relative text-right" data-node-id="64:47778">
        <p class="leading-[1.2]">2026-2027</p>
      </div>
    </div>
{/snippet}

{#snippet FooterTablet1()}
    <div class="content-stretch flex flex-col gap-[40px] items-start relative shrink-0 w-full" data-name="Footer" data-node-id="64:47773">
      {@render ContentTablet()}
      {@render BaseTablet()}
    </div>
{/snippet}

{#snippet FooterTablet()}
    <footer class="max-w-[1500px] relative shrink-0 w-full" data-name="Footer" data-node-id="64:47766">
      <div class="flex flex-col items-center max-w-[inherit] size-full">
        <div class="content-stretch flex flex-col gap-[43px] items-center max-w-[inherit] px-[32px] relative size-full">
          {@render InnerTablet()}
          {@render FooterTablet1()}
        </div>
      </div>
    </footer>
{/snippet}

{#snippet TabletTablet()}
    <div class="bg-[#fdf9f6] content-stretch flex flex-col items-center pb-[10px] pt-[22px] px-[10px] relative size-full" data-breakpoint="true" data-breakpoint-id="node-64_47572" data-height="1211" data-name="Tablet" data-node-id="64:47572" data-width="800">
      {@render Header1Tablet()}
      {@render FeatureGallery1Tablet()}
      {@render FooterTablet()}
    </div>
{/snippet}

{#snippet Frame1171275481Desktop()}
    <div class="content-stretch flex gap-[10px] h-[54px] items-center justify-center relative shrink-0" data-node-id="64:47565">
      <div class="[word-break:break-word] flex flex-col font-['Casual_Human:Regular',cursive] justify-end leading-[0] not-italic relative shrink-0 text-[#f85452] text-[55.008px] text-left tracking-[-0.02em] w-[393.777px]" data-node-id="64:47566">
        <p class="leading-[1.4]">JAY & ALLYSSA</p>
      </div>
    </div>
{/snippet}

{#snippet CompanyDesktop()}
    <div class="content-stretch flex h-[56px] items-center relative shrink-0 w-[124px]" data-name="Company" data-node-id="64:47564">
      {@render Frame1171275481Desktop()}
    </div>
{/snippet}

{#snippet Frame1171275480Desktop()}
    <a class="content-stretch cursor-pointer flex items-start relative shrink-0 w-[339.5px]" href="/" target="_self" data-node-id="64:47562">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] mr-[-38px] not-italic relative shrink-0 text-[#f85452] text-[16px] text-left tracking-[-0.02em] whitespace-nowrap" data-node-id="64:47563">
        <h2 class="block leading-[1.2] mb-0 whitespace-pre">Created </h2>
        <h2 class="block leading-[1.2] whitespace-pre">by:</h2>
      </div>
      {@render CompanyDesktop()}
    </a>
{/snippet}

{#snippet PrimaryButtonDesktop()}
    <a class="bg-[#f85452] content-stretch cursor-pointer flex gap-[8px] h-[56px] items-center justify-center overflow-clip px-[12px] py-[8px] relative shrink-0" data-name="Primary button" data-node-id="64:47569" href="/#itinerary" data-site-hover="button">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[16px] text-center text-white tracking-[-0.005em] whitespace-nowrap" data-node-id="64:47570">
        <p class="leading-[1.45]">Full Itinerary</p>
      </div>
    </a>
{/snippet}

{#snippet ButtonsDesktop()}
    <nav class="content-stretch flex items-center relative shrink-0" data-name="Buttons" data-node-id="64:47568">
      {@render PrimaryButtonDesktop()}
    </nav>
{/snippet}

{#snippet MenuDesktop()}
    <div class="backdrop-blur-[35px] content-stretch flex gap-[120px] items-center pl-[16px] pr-[8px] py-[8px] relative shrink-0" data-name="Menu" data-node-id="64:47561">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      {@render Frame1171275480Desktop()}
      {@render ButtonsDesktop()}
    </div>
{/snippet}

{#snippet Header1Desktop()}
    <header class="content-stretch fixed flex items-center justify-center left-[10.13px] p-[24px] top-0 w-[1260px] z-[9999]" data-name="Header 1" data-node-id="64:47560">
      {@render MenuDesktop()}
    </header>
{/snippet}

{#snippet Frame1171275482Desktop()}
    <div class="absolute content-stretch flex items-center justify-center left-0 py-[8px] top-[360px] w-[1132px]" data-node-id="64:47356">
      <div aria-hidden="true" class="absolute border-[#f85452] border-solid border-t inset-0 pointer-events-none"></div>
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[#f85452] text-[20px] text-center tracking-[-0.04em] uppercase w-[413.332px]" data-node-id="64:47357">
        <p class="leading-[1.2]">Home Jan.3</p>
      </div>
    </div>
{/snippet}

{#snippet EditTextVibrantOrangeDesktop()}
    <div class="-translate-x-1/2 -translate-y-1/2 absolute h-[170.579px] left-[calc(50%+0.5px)] top-1/2 w-[129px]" data-name="Edit text/Vibrant orange" data-node-id="64:48245">
      <div aria-hidden="true" class="absolute border-[#f85452] border-[1.066px] border-solid inset-0 pointer-events-none"></div>
    </div>
{/snippet}

{#snippet CopyOfPhotoToVectorCopyOfPhotoToVector202611262137151Desktop()}
    <div class="absolute h-[104.953px] left-[8.31px] top-[15.09px] w-[105.978px]" data-name="Copy of Photo to vector_Copy of Photo to vector_2026-11-26_21-37-15 1" data-node-id="64:48247">
      <svg class="absolute block inset-0 size-full" fill="none" height="104.953" preserveAspectRatio="none" viewBox="0 0 105.978 104.953" width="105.978">
        <g clip-path="url(#clip0_0_30731)" id="Copy of Photo to vector_Copy of Photo to vector_2026-11-26_21-37-15 1">
          <path d="M-0.000746101 0H105.977V104.953H-0.000746101V0Z" fill="#F85452" id="Vector" />
          <path d="M52.3628 49.1114C53.4909 48.467 55.4097 47.616 56.6278 47.0314L65.3301 42.8726L74.1302 38.6499C78.7306 36.4228 83.4069 34.1837 88.3043 32.6762C90.2422 32.0797 94.4234 31.1391 96.2118 32.0843C96.5347 32.156 97.5479 32.454 97.7978 32.6331C98.9761 32.6484 102.267 32.5615 102.269 34.299C102.27 35.3021 101.03 36.835 100.346 37.4892C100.282 37.5508 100.214 37.6095 100.145 37.6652C99.8082 38.1132 98.9813 38.8444 98.5419 39.215C94.9274 42.2654 90.6251 44.3068 86.3876 46.3334L77.8126 50.3925L74.6591 51.8583C73.0705 52.5974 72.7015 52.5151 71.9336 54.1939C72.7646 53.8234 76.1008 52.4116 76.982 52.38C77.5947 52.2801 78.0201 52.2817 78.5453 52.6802C79.3339 53.2774 79.8426 54.4196 79.9715 55.3775C80.1044 56.3623 79.9756 57.4983 78.9634 57.949L78.9707 58.0225C77.5192 58.8371 75.8643 59.5114 74.315 60.1226C73.1765 60.5724 72.0609 60.9377 70.8231 60.7607C71.0916 62.924 71.0026 62.584 68.9974 63.5098C68.6414 63.6744 68.2492 63.8374 67.9014 64.018C67.0166 63.4658 66.0101 62.8055 65.1138 62.3045C64.5788 62.5068 62.7272 63.4099 62.364 63.3887L62.2998 63.3219C62.3159 62.8303 63.2789 61.9132 63.5267 61.4718C63.5076 61.4376 63.489 61.4035 63.4698 61.3693C63.2633 61.2684 63.2509 61.242 63.0041 61.3228C62.4059 61.5173 61.1992 62.3123 60.5787 62.0509C60.5854 61.7083 61.5133 60.8249 61.6281 60.4331C60.9901 60.3974 59.7606 61.4609 58.2309 61.4956C58.5513 60.989 58.9047 60.6034 59.2819 60.1423C57.5857 60.7706 56.1673 61.4009 54.3923 61.8925C53.5101 62.1373 52.3266 62.3795 51.5206 62.6507C51.0078 62.823 49.7377 63.5124 49.1878 63.7872C48.0319 64.3611 46.8647 64.9123 45.6871 65.4396C41.3744 67.3022 36.8312 68.5763 32.1794 69.2294C31.553 69.3231 29.7927 69.5751 29.1804 69.5669C28.2879 69.7516 27.0508 69.6947 26.2503 69.8427C26.3667 70.0306 26.3229 70.4068 26.3127 70.6485C25.7832 70.9041 25.1623 71.1106 24.5944 71.2633C24.1401 71.0966 22.6769 70.4275 22.2434 70.1843C20.007 70.1827 16.3035 71.3953 15.9742 68.2741C14.7574 67.8766 13.0268 67.4678 11.7593 67.1247C9.14541 66.4022 6.52747 65.6953 3.90561 65.0028C4.25931 64.8284 5.36503 64.2949 5.69605 64.2685C6.61896 64.195 7.90581 64.3171 8.85226 64.359C11.4356 64.4641 14.0181 64.5904 16.5994 64.7384C15.845 62.7884 14.711 60.4839 13.8567 58.5369L11.357 52.9053C10.7628 51.5603 10.1503 50.1027 9.51297 48.7871C10.5257 48.3135 12.1415 47.409 13.142 47.1237C13.6167 47.3396 15.3744 48.714 15.9065 49.1091C18.1457 50.7504 20.3762 52.4033 22.5981 54.0682C23.8963 55.0292 25.2334 56.0523 26.5988 56.9093C27.5605 57.4833 28.5149 57.6608 29.6031 57.6489C31.5954 57.6261 33.9068 57.0035 35.8476 57.0149C36.0625 56.9554 37.0671 56.4456 37.328 56.3173L40.9807 54.5137C41.4214 54.2959 42.3981 53.7799 42.8154 53.6464C42.363 53.4249 39.8515 52.7055 39.209 52.499C38.6759 52.7324 36.3141 53.8648 35.855 53.5527C35.8745 53.2603 36.6912 52.1652 36.9162 51.8407C35.777 51.4156 34.1658 50.9824 32.9754 50.6207L25.3954 48.3417C24.209 47.9916 22.9684 47.7184 21.8107 47.2859C21.4244 47.1416 21.0121 46.9436 20.6888 46.6848C20.2777 46.3558 17.0476 41.5509 16.6747 40.8856C17.0746 40.7736 17.3175 40.7325 17.7261 40.6968C18.198 40.9497 18.9191 41.548 19.355 41.8962L21.7122 43.7906C22.2049 44.1869 22.9822 44.8215 23.5702 45.0433C24.7472 45.4874 26.3526 45.6197 27.6222 45.778C28.8514 45.9302 30.0798 46.0889 31.3073 46.254L44.3233 48.0219L49.6529 48.7583C50.3345 48.8533 51.7745 49.0953 52.3628 49.1114Z" fill="#2A1F20" id="Vector_2" />
          <path d="M13.142 47.1229C13.6167 47.3388 15.3744 48.7133 15.9065 49.1083C18.1457 50.7497 20.3762 52.4025 22.5981 54.0674C23.8963 55.0284 25.2334 56.0516 26.5988 56.9086C27.5605 57.4825 28.5149 57.66 29.6031 57.6481C31.5954 57.6253 33.9068 57.0028 35.8476 57.0141C36.0625 56.9546 37.0671 56.4449 37.328 56.3165L40.9807 54.513C41.4214 54.2951 42.3981 53.7791 42.8154 53.6456C42.5778 54.13 41.986 54.7717 41.9246 55.2587C42.2764 55.6862 44.8849 54.3789 45.3713 54.1709C46.2355 54.5207 46.8081 54.7774 47.625 55.238C47.2367 55.7768 46.7686 56.4174 46.4519 57.0022C47.4733 56.9282 48.128 56.6415 49.0804 56.2876L51.5203 57.9949C50.8977 58.3525 49.9769 58.7509 49.304 59.0646L45.4032 60.8769C39.9145 63.4247 34.1154 66.063 29.1804 69.5661C28.2879 69.7508 27.0508 69.6939 26.2503 69.8419C26.3667 70.0298 26.3229 70.406 26.3127 70.6477C25.7832 70.9034 25.1623 71.1098 24.5944 71.2625C24.1401 71.0959 22.6769 70.4267 22.2434 70.1835C20.007 70.1819 16.3035 71.3945 15.9742 68.2733C14.7574 67.8759 13.0268 67.467 11.7593 67.1239C9.14541 66.4015 6.52747 65.6945 3.90561 65.0021C4.25931 64.8277 5.36503 64.2941 5.69605 64.2677C6.61896 64.1942 7.90581 64.3164 8.85226 64.3583C11.4356 64.4633 14.0181 64.5896 16.5994 64.7376C15.845 62.7876 14.711 60.4831 13.8567 58.5362L11.357 52.9045C10.7628 51.5595 10.1503 50.1019 9.51297 48.7864C10.5257 48.3128 12.1415 47.4082 13.142 47.1229Z" fill="#FAF6F5" id="Vector_3" />
          <path d="M13.142 47.1229C13.6167 47.3388 15.3744 48.7133 15.9065 49.1083C18.1457 50.7497 20.3762 52.4025 22.5981 54.0674C23.8963 55.0284 25.2334 56.0516 26.5988 56.9086C27.5605 57.4825 28.5149 57.66 29.6031 57.6481C31.5954 57.6253 33.9068 57.0028 35.8476 57.0141C35.101 57.4307 34.2104 57.836 33.4304 58.2174L29.19 60.2916L24.0607 62.7964C23.1031 63.2632 22.0345 63.8092 21.0682 64.2351L20.4688 64.5187C20.2136 64.6543 19.9454 64.7914 19.6947 64.9322C20.6072 64.9953 21.5209 65.0404 22.4353 65.0673C22.1128 65.7256 21.6462 66.3192 20.989 66.6535C19.6967 67.3102 18.1213 67.9597 16.7496 68.4255L16.6811 68.4477L15.9742 68.2733C14.7574 67.8759 13.0268 67.467 11.7593 67.1239C9.14541 66.4015 6.52747 65.6945 3.90561 65.0021C4.25931 64.8277 5.36503 64.2941 5.69605 64.2677C6.61896 64.1942 7.90581 64.3164 8.85226 64.3583C11.4356 64.4633 14.0181 64.5896 16.5994 64.7376C15.845 62.7876 14.711 60.4831 13.8567 58.5362L11.357 52.9045C10.7628 51.5595 10.1503 50.1019 9.51297 48.7864C10.5257 48.3128 12.1415 47.4082 13.142 47.1229Z" fill="#2A1F20" id="Vector_4" />
          <path d="M17.4884 54.0019C17.8945 54.3725 18.2948 54.7498 18.689 55.1332C18.8868 54.8926 19.0926 54.6142 19.285 54.3652C19.4315 55.2109 19.5319 56.1108 19.7308 56.9327C20.0476 56.4317 20.233 55.8107 20.4258 55.2471L20.8847 55.73C21.242 55.4888 21.5802 55.2088 21.9134 54.9356C21.9752 55.4836 21.8692 56.0167 22.089 56.3939C22.2416 56.529 22.4175 56.5135 22.6255 56.528C22.1542 57.254 21.7762 57.9542 21.3849 58.7259C21.5582 58.9872 21.7634 59.2667 21.9454 59.5254C21.2295 59.7107 20.5289 59.8862 19.8234 60.1092C20.1133 61.2866 20.6714 63.0849 21.0685 64.239L20.4691 64.5226C20.289 63.411 19.7496 61.4558 19.4679 60.3007C18.9956 60.5667 18.0794 61.2415 17.5945 61.5733C17.5915 61.239 17.5675 60.9678 17.5374 60.6355C16.9732 60.3768 15.9465 60.1154 15.3341 59.9477L15.7068 59.467C15.4546 59.0819 15.15 58.6638 14.8848 58.2824C15.2845 58.2228 15.5857 58.1664 15.9792 58.0764C16.0231 57.8471 16.04 57.5853 16.0619 57.3508C16.3396 57.4962 17.161 57.9972 17.4486 57.8834C17.4633 57.5159 16.5882 56.1652 16.356 55.7786C16.6254 55.8433 16.9483 55.8925 17.2247 55.9416C17.3405 55.3837 17.4175 54.5867 17.4884 54.0019Z" fill="#F85452" id="Vector_5" />
          <path d="M26.2508 69.8476C26.3672 70.0354 26.3233 70.4117 26.3132 70.6533C25.7837 70.909 25.1627 71.1155 24.5949 71.2682C24.1405 71.1015 22.6773 70.4324 22.2439 70.1891C23.5415 70.0499 24.9441 69.9583 26.2508 69.8476Z" fill="#2A1F20" id="Vector_6" />
          <path d="M52.3629 49.1114C53.491 48.467 55.4098 47.616 56.6279 47.0314L65.3302 42.8726L74.1303 38.6499C78.7306 36.4228 83.407 34.1837 88.3044 32.6762C90.2423 32.0797 94.4235 31.1391 96.2118 32.0843C96.5347 32.156 97.548 32.454 97.7979 32.6331C98.9762 32.6483 102.267 32.5615 102.269 34.299C102.27 35.3021 101.03 36.835 100.346 37.4892C100.282 37.5508 100.214 37.6095 100.145 37.6652C96.8965 38.1111 95.4387 38.5941 92.2801 39.6463C86.5124 41.5675 81.2311 44.2233 75.7438 46.8118L69.9264 49.5703C69.2231 49.9082 68.0407 50.4249 67.4156 50.7789C66.0391 54.535 61.9656 49.2539 64.1519 46.3769C62.3848 46.911 61.1185 47.3792 59.4264 48.1245C58.3547 48.5964 56.9725 49.2531 55.9112 49.6332C54.8085 49.4671 53.4336 49.3129 52.3629 49.1114Z" fill="#FAF6F5" id="Vector_7" />
          <path d="M96.2157 32.0876C96.5386 32.1594 97.5518 32.4574 97.8017 32.6365C97.0545 32.7705 96.4371 32.9775 95.7116 33.126C95.2749 32.9842 95.411 33.0134 95.1109 33.2697C94.9846 33.3008 94.8785 33.327 94.7931 33.3481C94.6275 33.6253 94.4977 33.8165 94.3098 34.0787L93.6858 33.7963C93.2713 33.8452 92.3797 33.9832 92.1897 33.529C91.9253 32.8956 93.6247 32.6071 93.9926 32.4935C94.1701 32.4387 94.2105 32.4456 94.3347 32.5322L94.3781 32.516L94.3331 32.2607L94.3916 32.1827C95.1486 32.1787 95.4591 32.1679 96.2157 32.0876Z" fill="#2A1F20" id="Vector_8" />
          <path d="M65.2421 46.8322C66.7361 47.0821 67.623 50.5916 66.3956 51.1909C64.8675 50.8678 64.0012 47.5214 65.2421 46.8322Z" fill="#2A1F20" id="Vector_9" />
          <path d="M76.985 52.3836C77.5977 52.2837 78.023 52.2852 78.5483 52.6837C79.3369 53.2809 79.8456 54.4231 79.9744 55.381C80.1074 56.3659 79.9786 57.5018 78.9664 57.9526C78.2911 58.0069 77.7679 57.7761 77.3275 57.2524C76.2967 56.0269 75.6209 53.5961 76.985 52.3836Z" fill="#FAF6F5" id="Vector_10" />
          <path d="M77.8252 52.8745C79.2679 52.8838 80.2583 56.2783 79.0961 57.1109C77.5918 56.9893 76.7245 53.8164 77.8252 52.8745Z" fill="#2A1F20" id="Vector_11" />
        </g>
        <defs>
          <clipPath id="clip0_0_30731">
            <rect fill="white" height="104.953" width="105.978" />
          </clipPath>
        </defs>
      </svg>
    </div>
{/snippet}

{#snippet Frame1171275483Desktop()}
    <div class="[word-break:break-word] absolute border-[#faf6f5] border-solid border-t content-stretch flex flex-col font-['Fragment_Mono:Regular',monospace] items-center leading-[0] left-0 not-italic py-[4.264px] text-[#faf6f5] text-center top-[128.09px] tracking-[0.1em] uppercase w-[122.603px]" data-node-id="64:48259">
      <div class="flex flex-col justify-center mb-[-2px] relative shrink-0 text-[17.058px] w-full" data-node-id="64:48260">
        <p class="leading-[1.2]">HOME</p>
      </div>
      <div class="flex flex-col justify-center relative shrink-0 text-[8.529px] w-full" data-node-id="64:48261">
        <p class="leading-[1.2]">JAN.3</p>
      </div>
    </div>
{/snippet}

{#snippet Frame1171275484Desktop()}
    <div class="absolute bg-[#0a58ea] content-stretch flex items-center justify-center left-[99.8px] p-[4px] top-[3.09px]" data-node-id="64:48262">
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[#faf6f5] text-[8.529px] text-center tracking-[0.1em] uppercase whitespace-nowrap" data-node-id="64:48263">
        <p class="leading-[1.2]">09</p>
      </div>
    </div>
{/snippet}

{#snippet EditTextVibrantOrangeDesktop1()}
    <div class="-translate-x-1/2 -translate-y-1/2 absolute bg-[#f85452] h-[164.182px] left-[calc(50%+0.5px)] overflow-clip top-1/2 w-[122.603px]" data-name="Edit text/Vibrant orange" data-node-id="64:48246">
      {@render CopyOfPhotoToVectorCopyOfPhotoToVector202611262137151Desktop()}
      {@render Frame1171275483Desktop()}
      {@render Frame1171275484Desktop()}
    </div>
{/snippet}

{#snippet BasicStampDesktop()}
    <div class="h-[200px] relative shrink-0 w-[158px]" data-name="Basic stamp" data-node-id="64:48242">
      <div class="-translate-y-1/2 absolute aspect-[158/200] drop-shadow-[0px_0px_8px_#00000040] left-0 right-0 top-1/2" data-name="Basic stamp border color/vibrant blue" data-node-id="64:48243">
        <svg class="absolute block inset-0 size-full" fill="none" height="200" preserveAspectRatio="none" viewBox="0 0 158 200" width="158">
          <path d="M157.891 11.1534V0H150.007C150.007 4.04392 146.719 7.32688 142.646 7.32688C138.574 7.32688 135.285 4.04392 135.285 0H128.752C128.752 4.04392 125.464 7.32688 121.391 7.32688C117.319 7.32688 114.03 4.04392 114.03 0H107.497C107.497 4.04392 104.208 7.32688 100.136 7.32688C96.0631 7.32688 92.7746 4.04392 92.7746 0H86.2412C86.2412 4.04392 82.9527 7.32688 78.8802 7.32688C74.8077 7.32688 71.5192 4.04392 71.5192 0H64.9858C64.9858 4.04392 61.6973 7.32688 57.6248 7.32688C53.5523 7.32688 50.2638 4.04392 50.2638 0H43.7304C43.7304 4.04392 40.4419 7.32688 36.3694 7.32688C32.2969 7.32688 29.0084 4.04392 29.0084 0H22.475C22.475 4.04392 19.1865 7.32688 15.1358 7.32688C11.085 7.32688 7.88367 4.04392 7.88367 0H0V11.1534C4.05072 11.1534 7.36099 14.4364 7.36099 18.4803C7.36099 22.5242 4.0725 25.8072 0 25.8072V31.5034C4.05072 31.5034 7.36099 34.7864 7.36099 38.8303C7.36099 42.8742 4.0725 46.1572 0 46.1572V51.8535C4.05072 51.8535 7.36099 55.1364 7.36099 59.1803C7.36099 63.2243 4.0725 66.5072 0 66.5072V72.2035C4.05072 72.2035 7.36099 75.4865 7.36099 79.5304C7.36099 83.5743 4.0725 86.879 0 86.879V92.5753C4.05072 92.5753 7.36099 95.8582 7.36099 99.9239C7.36099 103.99 4.0725 107.273 0 107.273V112.969C4.05072 112.969 7.36099 116.252 7.36099 120.317C7.36099 124.383 4.0725 127.666 0 127.666V133.362C4.05072 133.362 7.36099 136.645 7.36099 140.711C7.36099 144.777 4.0725 148.06 0 148.06V153.756C4.05072 153.756 7.36099 157.039 7.36099 161.104C7.36099 165.17 4.0725 168.453 0 168.453V174.149C4.05072 174.149 7.36099 177.432 7.36099 181.498C7.36099 185.564 4.0725 188.847 0 188.847V200H7.88367C7.88367 195.956 11.1722 192.651 15.2447 192.651C19.3172 192.651 22.5839 195.934 22.5839 200H29.1173C29.1173 195.956 32.4058 192.651 36.4783 192.651C40.5508 192.651 43.8393 195.934 43.8393 200H50.3727C50.3727 195.956 53.6612 192.651 57.7337 192.651C61.8062 192.651 65.0947 195.934 65.0947 200H71.6281C71.6281 195.956 74.9166 192.651 78.9891 192.651C83.0616 192.651 86.3501 195.934 86.3501 200H92.8835C92.8835 195.956 96.172 192.651 100.245 192.651C104.317 192.651 107.606 195.934 107.606 200H114.139C114.139 195.956 117.427 192.651 121.5 192.651C125.572 192.651 128.861 195.934 128.861 200H135.394C135.394 195.956 138.683 192.651 142.755 192.651C146.828 192.651 150.116 195.934 150.116 200H158V188.847C153.949 188.847 150.639 185.564 150.639 181.498C150.639 177.432 153.928 174.149 158 174.149V168.453C153.949 168.453 150.639 165.17 150.639 161.104C150.639 157.039 153.928 153.756 158 153.756V148.06C153.949 148.06 150.639 144.777 150.639 140.711C150.639 136.645 153.928 133.362 158 133.362V127.666C153.949 127.666 150.639 124.383 150.639 120.317C150.639 116.252 153.928 112.969 158 112.969V107.273C153.949 107.273 150.639 103.99 150.639 99.9239C150.639 95.8582 153.928 92.5753 158 92.5753V86.879C153.949 86.879 150.639 83.596 150.639 79.5304C150.639 75.4647 153.928 72.2035 158 72.2035V66.5072C153.949 66.5072 150.639 63.2243 150.639 59.1803C150.639 55.1364 153.928 51.8535 158 51.8535V46.1572C153.949 46.1572 150.639 42.8742 150.639 38.8303C150.639 34.7864 153.928 31.5034 158 31.5034V25.8072C153.949 25.8072 150.639 22.5242 150.639 18.4803C150.639 14.4364 153.928 11.1534 158 11.1534H157.891Z" fill="#FAF6F5" id="Stamp frame - vibrant blue" />
        </svg>
      </div>
      <div class="-translate-x-1/2 -translate-y-1/2 absolute bg-[#faf6f5] h-[160px] left-[calc(50%+0.5px)] top-1/2 w-[121px]" data-name="stamp background color" data-node-id="64:48244"></div>
      {@render EditTextVibrantOrangeDesktop()}
      {@render EditTextVibrantOrangeDesktop1()}
    </div>
{/snippet}

{#snippet Component16Desktop()}
    <div aria-label="Woman gazing through two glasses of water" class="h-[400px] min-w-[360px] relative shrink-0 w-full" data-name="16" data-node-id="64:47355" data-appear="true" data-site-hover="stamp">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <div class="flex flex-col items-center justify-center min-w-[inherit] size-full">
        <div class="content-stretch flex flex-col gap-[4px] items-center justify-center min-w-[inherit] pb-[50px] pt-[21px] px-[13px] relative size-full">
          {@render Frame1171275482Desktop()}
          {@render BasicStampDesktop()}
        </div>
      </div>
    </div>
{/snippet}

{#snippet TextBlock1Desktop()}
    <div class="content-stretch flex flex-[1_0_50px] flex-col gap-[16px] h-[173px] items-start min-w-[360px] p-[24px] relative" data-name="Text block 1" data-node-id="64:47531">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <h5 class="[word-break:break-word] block font-['Rubik:ExtraBold',sans-serif] font-extrabold leading-[1.2] relative shrink-0 text-[#f85452] text-[20px] tracking-[-0.04em] uppercase whitespace-nowrap" data-node-id="64:47532">
        At a glance
      </h5>
      <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] min-w-full not-italic relative shrink-0 text-[#f85452] text-[14px] tracking-[-0.02em] w-[min-content]" data-node-id="64:47533">
        <p class="leading-[1.2]">Once last quick sleep with a 6:15am rush to the airport and back to Calgary</p>
      </div>
    </div>
{/snippet}

{#snippet Frame1171275486Desktop()}
    <div class="content-start flex flex-wrap gap-y-[24px] items-start relative shrink-0 w-full" data-node-id="64:47530">
      {@render TextBlock1Desktop()}
    </div>
{/snippet}

{#snippet PrimaryButtonDesktop1()}
    <div class="bg-[#f85452] flex-[1_0_0] h-[56px] min-w-px relative" role="button" tabindex={0} data-name="Primary button" data-node-id="64:47542" data-site-hover="button">
      <div class="flex flex-row items-center justify-center overflow-clip rounded-[inherit] size-full">
        <div class="content-stretch flex items-center justify-center px-[12px] py-[8px] relative size-full">
          <div class="[word-break:break-word] flex flex-col font-['Fragment_Mono:Regular',monospace] justify-center leading-[0] not-italic relative shrink-0 text-[16px] text-center text-white tracking-[-0.005em] whitespace-nowrap" data-node-id="64:47543">
            <p class="leading-[1.45]">Back</p>
          </div>
        </div>
      </div>
    </div>
{/snippet}

{#snippet ButtonsDesktop1()}
    <nav class="block content-stretch cursor-pointer flex items-center size-full" data-name="Buttons" data-node-id="64:47541">
      {@render PrimaryButtonDesktop1()}
    </nav>
{/snippet}

{#snippet Frame1171275487Desktop()}
    <div class="content-stretch flex items-start relative shrink-0 w-full" data-node-id="64:47540">
      <a class="block flex-[1_0_0] min-w-px relative" href="/jan2" target="_self">
        {@render ButtonsDesktop1()}
      </a>
    </div>
{/snippet}

{#snippet FeatureGallery1Desktop()}
    <section class="relative shrink-0 w-full" data-name="Feature gallery 1" data-node-id="64:47354">
      <div class="flex flex-col items-center justify-center size-full">
        <div class="content-stretch flex flex-col gap-[24px] items-center justify-center pb-[24px] pt-[120px] px-[64px] relative size-full">
          {@render Component16Desktop()}
          {@render Frame1171275486Desktop()}
          {@render Frame1171275487Desktop()}
        </div>
      </div>
    </section>
{/snippet}

{#snippet ArrowUpRightDesktop()}
    <div class="h-[156px] relative shrink-0 w-[157px]" data-name="arrow-up-right" data-node-id="64:47549" data-site-hover="arrow">
      <svg class="absolute block inset-0 size-full" fill="none" height="156" preserveAspectRatio="none" viewBox="0 0 157 156" width="157">
        <g id="arrow-up-right">
          <path d="M45.793 110.5L109.165 47.5312" id="Vector" stroke="#F85452" stroke-linecap="square" stroke-width="2" />
          <path d="M45.793 45.5H111.21V110.5" id="Vector_2" stroke="#F85452" stroke-linecap="square" stroke-width="2" />
        </g>
      </svg>
    </div>
{/snippet}

{#snippet TextDesktop()}
    <div class="flex-[1_0_0] h-[40px] min-w-px relative" data-name="text" data-node-id="64:47552">
      <div class="flex flex-row items-center justify-center size-full">
        <div class="content-stretch flex items-center justify-center pl-[157px] relative size-full">
          <div class="[word-break:break-word] flex flex-[1_0_0] flex-col font-['Fragment_Mono:Regular',monospace] h-full justify-center leading-[0] min-w-px not-italic relative text-[#f85452] text-[36px] text-center tracking-[-0.02em] uppercase" data-node-id="64:47553">
            <p class="leading-[1.1]">VIEW FULL ITINERARY</p>
          </div>
        </div>
      </div>
    </div>
{/snippet}

{#snippet InnerDesktop()}
    <a class="cursor-pointer relative shrink-0 w-full" href="https://figma.com/sites" target="_blank" data-name="inner" data-node-id="64:47548" rel="noopener noreferrer">
      <div aria-hidden="true" class="absolute border border-[#f85452] border-solid inset-0 pointer-events-none"></div>
      <div class="flex flex-row items-center size-full">
        <div class="content-stretch flex items-center justify-between px-px py-[2px] relative size-full">
          {@render ArrowUpRightDesktop()}
          {@render TextDesktop()}
        </div>
      </div>
    </a>
{/snippet}

{#snippet ContentDesktop()}
    <div class="content-stretch flex flex-col items-center relative shrink-0 w-full" data-name="Content" data-node-id="64:47555">
      <div class="[word-break:break-word] flex flex-col font-['cinema_sunday:Regular',Georgia,serif] justify-center leading-[0] not-italic relative shrink-0 text-[#f85452] text-[182px] text-center tracking-[0.1em] uppercase w-full" data-node-id="64:47556">
        <p class="leading-[1.2]">MoNTREAL</p>
      </div>
    </div>
{/snippet}

{#snippet BaseDesktop()}
    <div class="[word-break:break-word] content-stretch flex font-['Fragment_Mono:Regular',monospace] items-start justify-between leading-[0] not-italic relative shrink-0 text-[#f85452] text-[20px] tracking-[-0.04em] uppercase w-full" data-name="Base" data-node-id="64:47557">
      <div class="flex flex-[1_0_0] flex-col justify-center min-w-px relative" data-node-id="64:47558">
        <p class="leading-[1.2]">JAY & ALLYSSA</p>
      </div>
      <div class="flex flex-[1_0_0] flex-col justify-center min-w-px relative text-right" data-node-id="64:47559">
        <p class="leading-[1.2]">2026-2027</p>
      </div>
    </div>
{/snippet}

{#snippet FooterDesktop1()}
    <div class="content-stretch flex flex-col gap-[40px] items-start relative shrink-0 w-full" data-name="Footer" data-node-id="64:47554">
      {@render ContentDesktop()}
      {@render BaseDesktop()}
    </div>
{/snippet}

{#snippet FooterDesktop()}
    <footer class="max-w-[1500px] relative shrink-0 w-full" data-name="Footer" data-node-id="64:47547">
      <div class="flex flex-col items-center max-w-[inherit] size-full">
        <div class="content-stretch flex flex-col gap-[43px] items-center max-w-[inherit] px-[64px] relative size-full">
          {@render InnerDesktop()}
          {@render FooterDesktop1()}
        </div>
      </div>
    </footer>
{/snippet}

{#snippet DesktopDesktop()}
    <div class="bg-[#fdf9f6] content-stretch flex flex-col items-center pb-[10px] pt-[22px] px-[10px] relative size-full" data-breakpoint="true" data-breakpoint-id="node-64_47353" data-height="1338" data-name="Desktop" data-node-id="64:47353" data-width="1280">
      {@render Header1Desktop()}
      {@render FeatureGallery1Desktop()}
      {@render FooterDesktop()}
    </div>
{/snippet}

{#if width < 800}{@render MobileMobile()}{:else if width < 1280}{@render TabletTablet()}{:else}{@render DesktopDesktop()}{/if}
