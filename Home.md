Welcome to the CRLF-CIFAR10 wiki!
<h1 data-start="266" data-end="315">🧠 CRLF-CIFAR10 — Self-Supervised Learning Wiki</h1>
<p data-start="317" data-end="466">Welcome to the official documentation of <strong data-start="358" data-end="374">CRLF-CIFAR10</strong>, a fully-implemented <strong data-start="396" data-end="406">SimCLR</strong> based self-supervised learning project trained on CIFAR-10.</p>
<p data-start="468" data-end="746">This project demonstrates how a neural network can:<br>
✔ Learn image understanding <strong data-start="548" data-end="566">without labels</strong><br data-start="566" data-end="569">
✔ Build meaningful feature space using <strong data-start="608" data-end="632">contrastive learning</strong><br data-start="632" data-end="635">
✔ Achieve competitive performance with a simple <strong data-start="683" data-end="699">linear probe</strong><br data-start="699" data-end="702">
✔ Visualize embeddings using <strong data-start="731" data-end="746">PCA &amp; t-SNE</strong></p>
<blockquote data-start="748" data-end="847">
<p data-start="750" data-end="847"><strong data-start="750" data-end="806">CRLF — Contrastive Representation Learning Framework</strong><br data-start="806" data-end="809">
Unlabeled Data → Learned Intelligence.</p>
</blockquote>
<hr data-start="849" data-end="852">
<h2 data-start="854" data-end="869">🎯 Objective</h2>
<p data-start="871" data-end="963">Can a model understand images <strong data-start="901" data-end="919">without labels</strong>, and still classify them effectively later?</p>
<p data-start="965" data-end="1036">This project proves <strong data-start="985" data-end="992">YES</strong> using Self-Supervised Contrastive Learning.</p>
<p data-start="1038" data-end="1216">We:<br>
1️⃣ Train SimCLR Encoder on CIFAR-10 (no labels used)<br data-start="1095" data-end="1098">
2️⃣ Extract feature embeddings<br data-start="1128" data-end="1131">
3️⃣ Train a Linear Classifier<br data-start="1160" data-end="1163">
4️⃣ Evaluate accuracy<br data-start="1184" data-end="1187">
5️⃣ Visualize feature space</p>
<hr data-start="1218" data-end="1221">
<h2 data-start="1223" data-end="1263">🧪 Self-Supervised Algorithm — SimCLR</h2>
<p data-start="1265" data-end="1278"><strong data-start="1265" data-end="1278">Core Idea</strong></p>
<pre class="overflow-visible! px-0!" data-start="1280" data-end="1446"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Image</span></span><span> </span><span><span class="hljs-operator">--&gt;</span></span><span> </span><span><span class="hljs-variable">Two</span></span><span> </span><span><span class="hljs-variable">Augmented</span></span><span> </span><span><span class="hljs-variable">Views</span></span><span>
        </span><span><span class="hljs-operator">|</span></span><span>
     </span><span><span class="hljs-variable">Encoder</span></span><span>
        </span><span><span class="hljs-operator">|</span></span><span>
   </span><span><span class="hljs-built_in">Projection</span></span><span> </span><span><span class="hljs-built_in">Head</span></span><span>
        </span><span><span class="hljs-operator">|</span></span><span>
  </span><span><span class="hljs-variable">Contrastive</span></span><span> </span><span><span class="hljs-variable">Loss</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">NT</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-variable">Xent</span></span><span><span class="hljs-punctuation">)</span></span><span>
        </span><span><span class="hljs-operator">|</span></span><span>
 </span><span><span class="hljs-variable">Meaningful</span></span><span> </span><span><span class="hljs-variable">Representations</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1448" data-end="1490">📕 Paper: <a data-start="1458" data-end="1490" rel="noopener" target="_new" class="decorated-link" href="https://arxiv.org/abs/2002.05709">https://arxiv.org/abs/2002.05709<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
<hr data-start="1492" data-end="1495">
<h2 data-start="1497" data-end="1510">📦 Dataset</h2>
<p data-start="1512" data-end="1524"><strong data-start="1512" data-end="1524">CIFAR-10</strong></p>
<ul data-start="1525" data-end="1578">
<li data-start="1525" data-end="1542">
<p data-start="1527" data-end="1542">60,000 images</p>
</li>
<li data-start="1543" data-end="1557">
<p data-start="1545" data-end="1557">10 classes</p>
</li>
<li data-start="1558" data-end="1578">
<p data-start="1560" data-end="1578">32×32 resolution</p>
</li>
</ul>
<p data-start="1580" data-end="1643">🔗 Dataset Source<br data-start="1597" data-end="1600">
<a data-start="1600" data-end="1643" rel="noopener" target="_new" class="decorated-link" href="https://www.cs.toronto.edu/~kriz/cifar.html">https://www.cs.toronto.edu/~kriz/cifar.html<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
<hr data-start="1645" data-end="1648">
<h2 data-start="1650" data-end="1669">🏗️ Architecture</h2>
<pre class="overflow-visible! px-0!" data-start="1671" data-end="1903"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CIFAR</span><span><span class="hljs-number">-10</span></span><span> Images
        ↓
Strong Data Augmentations
        ↓
Backbone Encoder (ResNet</span><span><span class="hljs-number">-18</span></span><span> SimCLR)
        ↓
Projection Head (</span><span><span class="hljs-number">64</span></span><span>-D)
        ↓
Contrastive NT-Xent Loss
        ↓
</span><span><span class="hljs-keyword">Freeze</span></span><span> Encoder
        ↓
Train Linear Classifier
</span></span></code></div></div></pre>
<hr data-start="1905" data-end="1908">
<h2 data-start="1910" data-end="1923">📊 Results</h2>
<h3 data-start="1925" data-end="1958">🎯 Linear Evaluation Accuracy</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Metric | Result
-- | --
Accuracy | ~45.35%
Training Labels Used | ❌ None
Epochs | 10

</div></div>
<hr data-start="3482" data-end="3485">
<h2 data-start="3487" data-end="3509">🧪 Research Summary</h2>
<p data-start="3511" data-end="3534">This work demonstrates:</p>
<ul data-start="3535" data-end="3768">
<li data-start="3535" data-end="3600">
<p data-start="3537" data-end="3600">Self-supervised learning can learn powerful image understanding</p>
</li>
<li data-start="3601" data-end="3656">
<p data-start="3603" data-end="3656">Representations cluster meaningfully in feature space</p>
</li>
<li data-start="3657" data-end="3711">
<p data-start="3659" data-end="3711">Linear Probe accuracy validates learned intelligence</p>
</li>
<li data-start="3712" data-end="3768">
<p data-start="3714" data-end="3768">SimCLR is a strong foundation for modern vision models</p>
</li>
</ul>
<p data-start="3770" data-end="3809">Self-Supervision = Future of Vision AI.</p>
<hr data-start="3811" data-end="3814">
<h2 data-start="3816" data-end="3831">👨‍💻 Author</h2>
<p data-start="3833" data-end="3909"><strong data-start="3833" data-end="3844">MD AYAN</strong><br data-start="3844" data-end="3847">
Creator — CRLF (Contrastive Representation Learning Framework)</p>
<blockquote data-start="3911" data-end="3966">
<p data-start="3913" data-end="3966">“From unlabeled pixels to intelligent understanding.”</p>
</blockquote>
<hr data-start="3968" data-end="3971">
<p data-start="3973" data-end="4025"></p>