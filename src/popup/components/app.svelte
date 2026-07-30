<script lang="ts">
  import storage from '@/core/storage'
  import Warning from './warning.svelte'
  import Header from './header.svelte'
  import Radio from '@smui/radio'
  import Switch from '@smui/switch'
  import FormField from '@smui/form-field'
  import Select, { Option } from '@smui/select'
  import Chip, { Set, Text } from '@smui/chips'
  import Button from '@smui/button'
  import MD_PLUGINS from '@/config/md-plugins'
  import PAGE_THEMES from '@/config/page-themes'
  import { getDefaultData, type Data } from '@/core/data'
  import pkg from '../../../package.json'
  import i18n from '@/config/i18n'

  let localize = i18n()
  let homepage = pkg.homepage
  let isAllowViewFile = true
  let data = getDefaultData()
  let recentFiles: Array<{ name: string; path: string; handle: FileSystemFileHandle }> = []
  let showRecentMenu = false
  let filePickerSupported = false

  // Check File System Access API support
  if (typeof window !== 'undefined' && 'showOpenFilePicker' in window) {
    filePickerSupported = true
  }

  // Get if file allowed access
  chrome.extension.isAllowedFileSchemeAccess(
    (isAllow: boolean) => (isAllowViewFile = !!isAllow),
  )

  storage.get().then((_data: Data) => {
    data = { ...data, ..._data }
    // Load recent files from storage
    if (_data.recentFiles) {
      recentFiles = _data.recentFiles.map((f: any) => ({ ...f }))
    }
  })

  $: if (data.language) {
    updateConfig('language', data.language)
    changeLocale(data.language)
  }

  function updateConfig(key, value) {
    setTimeout(() => {
      chrome.runtime.sendMessage({ action: 'storage', data: { key, value } })
    }, 0)
  }

  function changeLocale(language) {
    localize = i18n(language)
  }

  async function openFile() {
    if (!filePickerSupported) {
      alert(localize('label_file_picker_unsupported') || 'File picker not supported in this browser')
      return
    }

    try {
      const [handle] = await (window as any).showOpenFilePicker({
        types: [
          {
            description: 'Markdown files',
            accept: {
              'text/markdown': ['.md', '.markdown', '.mkd', '.mdx'],
              'text/plain': ['.md', '.markdown', '.mkd', '.mdx'],
            },
          },
        ],
        multiple: false,
      })

      const file = await handle.getFile()
      const text = await file.text()
      
      // Save to recent files
      const recentFile = { name: file.name, path: handle.name || file.name, handle }
      recentFiles = [recentFile, ...recentFiles.filter(f => f.name !== file.name)].slice(0, 10)
      await storage.set({ recentFiles: recentFiles.map(f => ({ name: f.name, path: f.path })) })
      
      // Send to content script to render
      chrome.tabs.query({ currentWindow: true, active: true }, tabs => {
        if (tabs[0]?.id) {
          chrome.tabs.sendMessage(tabs[0].id, { 
            action: 'openFile', 
            data: { content: text, fileName: file.name } 
          })
        }
      })
      
      // Close popup
      window.close()
    } catch (err) {
      if (err.name !== 'AbortError') {
        console.error('Failed to open file:', err)
        alert(localize('label_open_file_error') || 'Failed to open file')
      }
    }
  }

  async function openRecentFile(file: { name: string; path: string; handle?: FileSystemFileHandle }) {
    try {
      let content: string
      let handleToUse = file.handle
      
      // If we don't have a handle, we can't use File System Access API
      // Fallback: user needs to pick the file again
      if (!handleToUse && filePickerSupported) {
        const [handle] = await (window as any).showOpenFilePicker({
          types: [{ description: 'Markdown files', accept: { 'text/markdown': ['.md', '.markdown', '.mkd', '.mdx'] } }],
          multiple: false,
        })
        handleToUse = handle
      }
      
      if (handleToUse) {
        const fileObj = await handleToUse.getFile()
        content = await fileObj.text()
        
        // Update recent files
        recentFiles = [file, ...recentFiles.filter(f => f.name !== file.name)].slice(0, 10)
        await storage.set({ recentFiles: recentFiles.map(f => ({ name: f.name, path: f.path })) })
        
        chrome.tabs.query({ currentWindow: true, active: true }, tabs => {
          if (tabs[0]?.id) {
            chrome.tabs.sendMessage(tabs[0].id, { 
              action: 'openFile', 
              data: { content, fileName: file.name } 
            })
          }
        })
        window.close()
      } else {
        alert(localize('label_cannot_open') || 'Cannot open file - please use Open File button')
      }
    } catch (err) {
      console.error('Failed to open recent file:', err)
      alert(localize('label_open_file_error') || 'Failed to open file')
    }
  }

  function clearRecentFiles() {
    recentFiles = []
    storage.set({ recentFiles: [] })
    showRecentMenu = false
  }

  function toggleRecentMenu() {
    showRecentMenu = !showRecentMenu
  }
</script>

<main>
  <Header {homepage} />

  {#if !isAllowViewFile}
    <Warning {localize} />
  {/if}

  <!-- File Open Section -->
  <div class="file-section">
    <Button
      class="open-file-btn"
      disabled={!data.enable || !filePickerSupported}
      on:click={openFile}
      label={localize('label_open_file') || 'Open File'}
    >
      <span class="material-icons" style="font-size: 18px; vertical-align: middle; margin-right: 8px;">folder_open</span>
      {localize('label_open_file') || 'Open File'}
    </Button>

    {#if recentFiles.length > 0}
      <div class="recent-files-wrapper">
        <Button
          class="recent-files-btn"
          disabled={!data.enable}
          on:click={toggleRecentMenu}
          label={localize('label_recent_files') || 'Recent Files'}
        >
          <span class="material-icons" style="font-size: 18px; vertical-align: middle; margin-right: 8px;">history</span>
          {localize('label_recent_files') || 'Recent Files'}
          <span class="material-icons" style="font-size: 16px; margin-left: 4px;">{showRecentMenu ? 'expand_less' : 'expand_more'}</span>
        </Button>

        {#if showRecentMenu}
          <div class="recent-files-menu" on:click|preventDefault>
            <div class="recent-files-header">
              <span>{localize('label_recent_files') || 'Recent Files'}</span>
              <button class="clear-recent" on:click={clearRecentFiles} title={localize('label_clear_recent') || 'Clear recent'}>
                <span class="material-icons">clear_all</span>
              </button>
            </div>
            <div class="recent-files-list">
              {#each recentFiles as file (file.name)}
                <button class="recent-file-item" on:click={() => openRecentFile(file)}>
                  <span class="material-icons">description</span>
                  <span class="file-name" title={file.path}>{file.name}</span>
                </button>
              {/each}
            </div>
          </div>
        {/if}
      </div>
    {/if}
  </div>

  <div class="form" disabled={!data.enable}>
    <div class="form-item inline">
      <span class="label-item">{localize('label_enable')}:</span>
      <FormField align="end">
        <Switch
          bind:checked={data.enable}
          color="primary"
          on:change={() => updateConfig('enable', data.enable)}
        />
      </FormField>
    </div>

    <div class="form-item inline">
      <span class="label-item">{localize('label_centered')}:</span>
      <FormField align="end">
        <Switch
          disabled={!data.enable}
          bind:checked={data.centered}
          color="primary"
          on:change={() => updateConfig('centered', data.centered)}
        />
      </FormField>
    </div>

    <div class="form-item inline">
      <span class="label-item">{localize('label_auto-refresh')}:</span>
      <FormField align="end">
        <Switch
          disabled={!data.enable}
          bind:checked={data.refresh}
          color="primary"
          on:change={() => updateConfig('refresh', data.refresh)}
        />
      </FormField>
    </div>

    <div class="form-item inline">
      <span class="label-item">{localize('label_folder-tree')}:</span>
      <FormField align="end">
        <Switch
          disabled={!data.enable}
          bind:checked={data.showFolderTree}
          color="primary"
          on:change={() => updateConfig('showFolderTree', data.showFolderTree)}
        />
      </FormField>
    </div>

    <div class="form-item">
      <div class="label-item">{localize('label_md-plugins')}:</div>
      <Set
        let:chip
        bind:selected={data.mdPlugins}
        chips={MD_PLUGINS}
        nonInteractive={!data.enable}
        filter={data.enable}
      >
        <Chip
          {chip}
          title={chip}
          on:click={() =>
            data.enable && updateConfig('mdPlugins', data.mdPlugins)}
          ><Text>{localize(chip)}</Text></Chip
        >
      </Set>
    </div>

    <div class="form-item">
      <div class="label-item">{localize('label_theme')}:</div>
      {#each PAGE_THEMES as mode}
        <FormField>
          <span slot="label"> {localize(mode)} </span>
          <Radio
            disabled={!data.enable}
            bind:group={data.pageTheme}
            bind:value={mode}
            on:change={() => updateConfig('pageTheme', mode)}
          />
        </FormField>
      {/each}
    </div>

    <div class="form-item">
      <div class="label-item">{localize('label_content-width')}:</div>
      <FormField style="padding-left: 10px">
        <input
          disabled={!data.enable}
          bind:value={data.contentWidth}
          type="number"
          min="300"
          max="2000"
          style="width: 100%; padding: 8px; border: 1px solid var(--color-side-border); border-radius: 4px;"
          on:change={() => updateConfig('contentWidth', data.contentWidth)}
        />
      </FormField>
    </div>

    <div class="form-item">
      <div class="label-item">{localize('label_font-family')}:</div>
      <FormField style="padding-left: 10px">
        <input
          disabled={!data.enable}
          bind:value={data.fontFamily}
          placeholder="system-ui, -apple-system, sans-serif"
          style="width: 100%; padding: 8px; border: 1px solid var(--color-side-border); border-radius: 4px;"
          on:change={() => updateConfig('fontFamily', data.fontFamily)}
        />
      </FormField>
    </div>

    <div class="form-item inline">
      <span class="label-item">{localize('label_font-size')}:</span>
      <FormField align="end" style="width: 80px;">
        <input
          disabled={!data.enable}
          bind:value={data.fontSize}
          type="number"
          min="10"
          max="24"
          style="width: 100%; padding: 8px; border: 1px solid var(--color-side-border); border-radius: 4px;"
          on:change={() => updateConfig('fontSize', data.fontSize)}
        />
      </FormField>
      <span class="label-item" style="margin-left: 10px;">{localize('label_line-height')}:</span>
      <FormField align="end" style="width: 80px;">
        <input
          disabled={!data.enable}
          bind:value={data.lineHeight}
          type="number"
          step="0.1"
          min="1"
          max="3"
          style="width: 100%; padding: 8px; border: 1px solid var(--color-side-border); border-radius: 4px;"
          on:change={() => updateConfig('lineHeight', data.lineHeight)}
        />
      </FormField>
    </div>

    <div class="form-item">
      <div class="label-item">{localize('label_custom-css')}:</div>
      <FormField style="padding-left: 10px">
        <textarea
          disabled={!data.enable}
          bind:value={data.customCSS}
          placeholder="Custom CSS styles"
          rows="3"
          style="width: 100%; padding: 8px; border: 1px solid var(--color-side-border); border-radius: 4px; font-family: monospace; font-size: 12px;"
          on:change={() => updateConfig('customCSS', data.customCSS)}
        />
      </FormField>
    </div>

    <div class="form-item">
      <div class="label-item">{localize('label_language')}:</div>
      <FormField style="padding-left: 10px">
        <Select bind:value={data.language}>
          {#each i18n.locales as locale}
            <Option value={locale}>{localize(locale)}</Option>
          {/each}
        </Select>
      </FormField>
    </div>
  </div>
</main>

<style>
  main {
    overflow: auto;
    box-sizing: border-box;
    width: 330px;
    max-height: 599px;
    padding: 22px 24px 10px;
    border: 1px solid #24315870;
    border-radius: 1px;
  }
  .form-item {
    margin-bottom: 6px;
  }
  .form-item.inline {
    display: flex;
    justify-content: space-between;
    margin-bottom: 15px;
  }
  .label-item {
    font-weight: bolder;
    font-size: 13px;
    color: #243158e3;
  }
</style>
